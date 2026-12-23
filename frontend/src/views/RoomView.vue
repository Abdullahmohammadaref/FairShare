<script setup>
import { supabase } from '../../utils/supabase'
import NewMemberForm from '../components/RoomView/NewMemberForm.vue'
import NewItemForm from '../components/RoomView/NewItemForm.vue'
import { ref, onMounted, onUnmounted, computed } from 'vue'
import { useRoute } from 'vue-router'
import { generateTransferPlan } from '../../utils/transferPlanAlgorithm.js'

const route = useRoute()

let membersChannel
let itemsChannel
let itemsConsumptionsChannel

const isAddMemberFormVisible = ref(false)
const isAddItemFormVisible = ref(false)
const addItemFormMember = ref(null)
const collapsedMembers = ref({})
const copiedUrl = ref(false)
const toastMessage = ref('')
let toastTimer

const members = ref([])
const items = ref([])
const itemConsumptions = ref([])

const showToast = (msg) => {
  toastMessage.value = msg
  clearTimeout(toastTimer)
  toastTimer = setTimeout(() => {
    toastMessage.value = ''
  }, 2000)
}

const toggleAddMemberForm = () => {
  isAddMemberFormVisible.value = !isAddMemberFormVisible.value
}
const toggleAddItemForm = (memberId = null) => {
  isAddItemFormVisible.value = !isAddItemFormVisible.value
  addItemFormMember.value = memberId
}
const toggleCollapse = (memberId) => {
  collapsedMembers.value[memberId] = !collapsedMembers.value[memberId]
}

const copyRoomUrl = async () => {
  const url = window.location.href
  try {
    await navigator.clipboard.writeText(url)
  } catch {
    const input = document.createElement('input')
    input.value = url
    document.body.appendChild(input)
    input.select()
    document.execCommand('copy')
    document.body.removeChild(input)
  }
  copiedUrl.value = true
  showToast('Room URL copied')
  setTimeout(() => {
    copiedUrl.value = false
  }, 1800)
}

const formatEuro = (val) => {
  const n = Number(val) || 0
  return `${n < 0 ? '-' : ''}€${Math.abs(n).toFixed(2)}`
}

const getInitials = (name = '') =>
  name
    .trim()
    .split(/\s+/)
    .slice(0, 2)
    .map((p) => p[0]?.toUpperCase() || '')
    .join('') || '?'

onMounted(async () => {
  try {
    const { data, error } = await supabase
      .from('Members')
      .select()
      .eq('room_id', route.params.roomId)
      .order('name', { ascending: true })
    if (error) throw error
    members.value = data.map((member) => ({ ...member, items: [] }))
  } catch (error) {
    alert(error.message)
  }

  try {
    const { data, error } = await supabase
      .from('Items')
      .select()
      .in('payer_id', members.value.map((m) => m.id))
      .order('name', { ascending: true })
    if (error) throw error
    items.value = data
  } catch (error) {
    alert(error.message)
  }

  try {
    const { data, error } = await supabase
      .from('ItemConsumptions')
      .select()
      .in('item_id', items.value.map((i) => i.id))
      .order('proportion', { ascending: true })
    if (error) throw error
    itemConsumptions.value = data
  } catch (error) {
    alert(error.message)
  }

  membersChannel = supabase
    .channel(`room:${route.params.roomId}`)
    .on('postgres_changes', { event: '*', schema: 'public', table: 'Members', filter: `room_id=eq.${route.params.roomId}` }, (payload) => {
      if (payload.eventType === 'INSERT') members.value.push(payload.new)
      else if (payload.eventType === 'UPDATE') members.value = members.value.map((m) => (m.id === payload.new.id ? payload.new : m))
      else if (payload.eventType === 'DELETE') members.value = members.value.filter((m) => m.id !== payload.old.id)
    })
    .subscribe()

  itemsChannel = supabase
    .channel(`room:${route.params.roomId}:membersItems`)
    .on('postgres_changes', { event: '*', schema: 'public', table: 'Items', filter: `room_id=eq.${route.params.roomId}` }, (payload) => {
      if (payload.eventType === 'INSERT') items.value.push(payload.new)
      else if (payload.eventType === 'UPDATE') items.value = items.value.map((i) => (i.id === payload.new.id ? payload.new : i))
      else if (payload.eventType === 'DELETE') items.value = items.value.filter((i) => i.id !== payload.old.id)
    })
    .subscribe()

  itemsConsumptionsChannel = supabase
    .channel(`room:${route.params.roomId}:itemsConsumptions`)
    .on('postgres_changes', { event: '*', schema: 'public', table: 'ItemConsumptions', filter: `room_id=eq.${route.params.roomId}` }, (payload) => {
      if (payload.eventType === 'INSERT') itemConsumptions.value.push(payload.new)
      else if (payload.eventType === 'UPDATE') itemConsumptions.value = itemConsumptions.value.map((c) => (c.id === payload.new.id ? payload.new : c))
      else if (payload.eventType === 'DELETE') itemConsumptions.value = itemConsumptions.value.filter((c) => c.id !== payload.old.id)
    })
    .subscribe()
})

onUnmounted(() => {
  if (membersChannel) supabase.removeChannel(membersChannel)
  if (itemsChannel) supabase.removeChannel(itemsChannel)
  if (itemsConsumptionsChannel) supabase.removeChannel(itemsConsumptionsChannel)
})

const membersItems = computed(() => {
  const updatedMembers = members.value.map((member) => {
    let totalMoneySpent = 0
    let totalValueConsumed = 0
    let moneyOwnedOrNeeded = 0

    const filteredMemberItems = items.value.filter((item) => item.payer_id === member.id)
    const memberItems = filteredMemberItems.map((memberItem) => {
      const filteredMemberItemConsumptions = itemConsumptions.value.filter((c) => c.item_id === memberItem.id)
      const itemConsumptionProportionsSum = filteredMemberItemConsumptions.reduce((acc, c) => acc + Number(c.proportion || 0), 0)
      const memberItemConsumptions = filteredMemberItemConsumptions.map((c) => {
        const valueConsumed =
          itemConsumptionProportionsSum > 0
            ? parseFloat(((Number(c.proportion || 0) / itemConsumptionProportionsSum) * memberItem.price).toFixed(2))
            : 0
        return { ...c, valueConsumed }
      })
      return { ...memberItem, memberItemConsumptions, itemConsumptionProportionsSum }
    })

    memberItems.forEach((it) => {
      totalMoneySpent += Number(it.price || 0)
    })

    return { ...member, memberItems, totalMoneySpent, totalValueConsumed, moneyOwnedOrNeeded }
  })

  const consumptions = updatedMembers.flatMap((m) => m.memberItems.map((it) => it.memberItemConsumptions))
  for (const member of updatedMembers) {
    for (const list of consumptions) {
      for (const c of list.filter((x) => x.member_id === member.id)) {
        member.totalValueConsumed += c.valueConsumed
      }
    }
    member.moneyOwnedOrNeeded = parseFloat((member.totalMoneySpent - member.totalValueConsumed).toFixed(2))
  }

  return { updatedMembers, transferPlan: generateTransferPlan(updatedMembers) }
})

const updateConsumptionProportion = async (c) => {
  try {
    const proportion = Number(c.proportion)
    c.proportion = Number.isFinite(proportion) ? Math.max(0, proportion) : 0
    const { error } = await supabase.from('ItemConsumptions').update({ proportion: c.proportion }).eq('id', c.id).select()
    if (error) throw error
  } catch (error) {
    alert(error.message)
  }
}
const adjustConsumptionProportion = (consumption, amount) => {
  const currentProportion = Number(consumption.proportion) || 0
  consumption.proportion = Number(Math.max(0, currentProportion + amount).toFixed(2))
  updateConsumptionProportion(consumption)
}
const updateMemberName = async (member) => {
  try {
    const { error } = await supabase.from('Members').update({ name: member.name }).eq('id', member.id).select()
    if (error) throw error
  } catch (error) {
    alert(error.message)
  }
}
const deleteMember = async (member) => {
  try {
    const { error } = await supabase.from('Members').delete().eq('id', member.id)
    if (error) throw error
    showToast('Member removed')
  } catch (error) {
    alert(error.message)
  }
}
const updateMemberItemName = async (item) => {
  try {
    const { error } = await supabase.from('Items').update({ name: item.name }).eq('id', item.id).select()
    if (error) throw error
  } catch (error) {
    alert(error.message)
  }
}
const updateMemberItemPrice = async (item) => {
  try {
    const { error } = await supabase.from('Items').update({ price: item.price }).eq('id', item.id).select()
    if (error) throw error
  } catch (error) {
    alert(error.message)
  }
}
const deleteMemberItem = async (item) => {
  try {
    const { error } = await supabase.from('Items').delete().eq('id', item.id)
    if (error) throw error
    showToast('Expense removed')
  } catch (error) {
    alert(error.message)
  }
}
</script>

<template>
  <NewMemberForm
    @closeForm="toggleAddMemberForm"
    @notify="showToast"
    :isFormVisible="isAddMemberFormVisible"
    :membersItems="membersItems.updatedMembers"
  />
  <NewItemForm
    @closeForm="toggleAddItemForm"
    @notify="showToast"
    :isFormVisible="isAddItemFormVisible"
    :memberId="addItemFormMember"
    :members="members"
  />

  <div class="min-h-screen flex flex-col bg-paper text-ink">
    <header class="sticky top-0 z-30 bg-surface/90 backdrop-blur-md border-b border-hairline">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-3">
        <span class="font-serif text-xl font-semibold tracking-tight text-ink">FairShare</span>

        <div class="flex items-center gap-2 shrink-0">
          <button
            type="button"
            @click="toggleAddMemberForm"
            class="px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-medium bg-sage text-white hover:bg-[#415a38] transition inline-flex items-center gap-1.5 cursor-pointer"
          >
            <span>+ Add Member</span>
          </button>
          <button
            type="button"
            @click="copyRoomUrl"
            class="px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-medium bg-surface text-ink hover:bg-stone border border-hairline transition inline-flex items-center gap-1.5 cursor-pointer"
          >
            <span>{{ copiedUrl ? 'Copied' : 'Copy Room URL' }}</span>
          </button>
        </div>
      </div>
    </header>

    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <section class="lg:col-span-7 xl:col-span-8 space-y-4">
          <h1 class="font-serif text-2xl font-semibold tracking-tight text-ink">Members & expenses</h1>

          <div class="space-y-3.5">
            <article
              v-for="member in membersItems.updatedMembers"
              :key="member.id"
              :class="['accordion-item bg-surface rounded-2xl border border-hairline overflow-hidden', { collapsed: collapsedMembers[member.id] }]"
            >
              <div class="px-4 sm:px-5 py-3.5 flex items-center justify-between gap-3 bg-surface">
                <button type="button" @click="toggleCollapse(member.id)" class="flex items-center gap-3 text-left min-w-0 flex-1 cursor-pointer">
                  <span class="chevron-icon text-xs text-muted">▾</span>
                  <div class="w-8 h-8 rounded-full bg-sageSoft text-sage border border-sage/20 flex items-center justify-center text-xs font-semibold shrink-0">
                    {{ getInitials(member.name) }}
                  </div>
                  <div class="min-w-0 flex-1">
                    <input
                      @click.stop
                      @change="updateMemberName(member)"
                      type="text"
                      v-model="member.name"
                      required
                      class="font-semibold text-sm text-ink bg-transparent hover:bg-paper focus:bg-paper px-1.5 py-0.5 rounded border border-transparent focus:border-sage focus:outline-none w-full max-w-[180px]"
                    />
                    <div class="text-xs text-muted tabular-nums px-1.5">
                      Paid {{ formatEuro(member.totalMoneySpent) }} · Consumed {{ formatEuro(member.totalValueConsumed) }}
                    </div>
                  </div>
                </button>

                <div class="flex items-center gap-2 shrink-0">
                  <span
                    :class="[
                      'px-2.5 py-1 rounded-full text-xs font-semibold tabular-nums border',
                      member.moneyOwnedOrNeeded > 0
                        ? 'bg-creditSoft text-credit border-credit/20'
                        : member.moneyOwnedOrNeeded < 0
                          ? 'bg-debtSoft text-debt border-debt/20'
                          : 'bg-stone text-muted border-hairline',
                    ]"
                  >
                    {{ member.moneyOwnedOrNeeded > 0 ? `+${formatEuro(member.moneyOwnedOrNeeded)}` : formatEuro(member.moneyOwnedOrNeeded) }}
                  </span>
                  <button
                    type="button"
                    @click="toggleAddItemForm(member.id)"
                    class="px-2.5 py-1.5 rounded-lg text-xs font-medium bg-stone text-ink hover:bg-sageSoft hover:text-sage border border-hairline transition cursor-pointer"
                  >
                    + Item
                  </button>
                  <button
                    type="button"
                    @click="deleteMember(member)"
                    class="p-1.5 rounded-lg text-muted hover:text-debt hover:bg-debtSoft transition cursor-pointer"
                    title="Remove member"
                  >
                    <img src="../assets/images/trash.svg" alt="delete" class="w-4 h-4" />
                  </button>
                </div>
              </div>

              <div class="accordion-content border-t border-hairline/70">
                <div class="accordion-inner">
                  <div class="p-4 sm:p-5 space-y-3 bg-paper/45">
                    <div v-for="memberItem in member.memberItems" :key="memberItem.id" class="bg-surface rounded-xl border border-hairline p-3.5 space-y-3">
                      <div class="flex flex-wrap items-center justify-between gap-2">
                        <input
                          @change="updateMemberItemName(memberItem)"
                          type="text"
                          v-model="memberItem.name"
                          required
                          class="flex-1 min-w-[140px] text-sm font-medium text-ink bg-transparent hover:bg-paper focus:bg-paper px-2 py-1 rounded-lg border border-transparent focus:border-sage focus:outline-none"
                        />
                        <div class="flex items-center gap-1.5">
                          <div class="flex items-center rounded-lg border border-hairline bg-paper px-2 py-1">
                            <span class="text-xs text-muted mr-1">€</span>
                            <input
                              @change="updateMemberItemPrice(memberItem)"
                              type="number"
                              v-model="memberItem.price"
                              step="0.01"
                              min="0"
                              required
                              class="no-spinner w-16 text-right text-sm font-semibold tabular-nums text-ink bg-transparent focus:outline-none"
                            />
                          </div>
                          <button
                            type="button"
                            @click="deleteMemberItem(memberItem)"
                            class="p-1.5 rounded-lg text-muted hover:text-debt hover:bg-debtSoft transition cursor-pointer"
                            title="Delete item"
                          >
                            <img src="../assets/images/trash.svg" alt="delete" class="w-3.5 h-3.5" />
                          </button>
                        </div>
                      </div>

                      <div class="space-y-1.5 pt-1 border-t border-hairline/60">
                        <div
                          v-for="itemConsumption in memberItem.memberItemConsumptions"
                          :key="itemConsumption.id"
                          class="grid grid-cols-12 items-center gap-2 text-xs"
                        >
                          <label :for="itemConsumption.member_id" class="col-span-3 sm:col-span-2 text-muted font-medium truncate">
                            {{ members.find((m) => m.id === itemConsumption.member_id)?.name }}
                          </label>
                          <div class="col-span-2 sm:col-span-5 flex items-center gap-2">
                            <div class="flex-1 h-1.5 rounded-full bg-stone overflow-hidden">
                              <div
                                class="h-full bg-sage rounded-full transition-all duration-200"
                                :style="{
                                  width: `${memberItem.itemConsumptionProportionsSum > 0 ? (itemConsumption.proportion / memberItem.itemConsumptionProportionsSum) * 100 : 0}%`,
                                }"
                              ></div>
                            </div>
                            <span class="text-[11px] text-muted tabular-nums w-10 text-right shrink-0">
                              {{ itemConsumption.proportion }}/{{ memberItem.itemConsumptionProportionsSum }}
                            </span>
                          </div>
                          <div class="col-span-5 sm:col-span-3 flex items-center justify-end gap-1">
                            <input
                              :id="itemConsumption.member_id"
                              @change="updateConsumptionProportion(itemConsumption)"
                              type="number"
                              v-model="itemConsumption.proportion"
                              step="0.01"
                              min="0"
                              required
                              class="no-spinner w-10 text-center py-0.5 rounded-md border border-hairline bg-paper text-ink tabular-nums focus:border-sage focus:outline-none"
                            />
                            <button
                              type="button"
                              @click="adjustConsumptionProportion(itemConsumption, 1)"
                              :aria-label="`Increase ${members.find((m) => m.id === itemConsumption.member_id)?.name || 'member'} proportion`"
                              class="w-6 h-6 shrink-0 rounded-md border border-hairline bg-paper text-ink hover:bg-sageSoft hover:text-sage focus:outline-none focus:ring-2 focus:ring-sage/40 cursor-pointer"
                            >
                              +
                            </button>
                            <button
                              type="button"
                              @click="adjustConsumptionProportion(itemConsumption, -1)"
                              :aria-label="`Decrease ${members.find((m) => m.id === itemConsumption.member_id)?.name || 'member'} proportion`"
                              :disabled="Number(itemConsumption.proportion) <= 0"
                              class="w-6 h-6 shrink-0 rounded-md border border-hairline bg-paper text-ink hover:bg-sageSoft hover:text-sage focus:outline-none focus:ring-2 focus:ring-sage/40 disabled:opacity-40 disabled:cursor-not-allowed cursor-pointer"
                            >
                              −
                            </button>
                          </div>
                          <span class="col-span-2 text-right font-semibold tabular-nums text-ink">
                            {{ formatEuro(itemConsumption.valueConsumed) }}
                          </span>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </article>
          </div>
        </section>

        <aside class="lg:col-span-5 xl:col-span-4 lg:sticky lg:top-24">
          <div class="bg-surface rounded-2xl border border-hairline overflow-hidden">
            <div class="px-5 py-4 border-b border-hairline flex items-center justify-between">
              <h2 class="font-serif text-xl font-semibold text-ink">Payment plan</h2>
              <span v-if="membersItems.transferPlan.length === 0" class="text-xs font-medium px-2.5 py-1 rounded-full bg-creditSoft text-credit">
                All settled
              </span>
            </div>

            <div class="p-4 space-y-2.5">
              <div
                v-for="(transfer, idx) in membersItems.transferPlan"
                :key="`${transfer.payer.id}-${transfer.reciver.id}`"
                class="flex items-center justify-between gap-3 p-3.5 rounded-xl bg-paper border border-hairline"
              >
                <div class="flex items-center gap-2.5 min-w-0">
                  <span class="w-5 h-5 rounded-full bg-surface border border-hairline text-[11px] font-semibold text-muted flex items-center justify-center tabular-nums shrink-0">
                    {{ idx + 1 }}
                  </span>
                  <div class="flex items-center gap-1.5 text-sm min-w-0">
                    <span class="font-semibold text-debt truncate">{{ transfer.payer.name }}</span>
                    <span class="text-muted">→</span>
                    <span class="font-semibold text-credit truncate">{{ transfer.reciver.name }}</span>
                  </div>
                </div>
                <span class="px-2.5 py-1 rounded-lg bg-surface border border-hairline text-sm font-semibold tabular-nums text-ink shrink-0">
                  {{ formatEuro(transfer.amount) }}
                </span>
              </div>
            </div>
          </div>
        </aside>
      </div>
    </main>

    <div
      v-if="toastMessage"
      class="fixed bottom-5 right-5 z-50 bg-ink text-white text-xs font-medium px-4 py-2.5 rounded-xl shadow-lg flex items-center gap-2"
    >
      <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
      <span>{{ toastMessage }}</span>
    </div>
  </div>
</template>
