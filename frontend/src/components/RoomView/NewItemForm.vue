<script setup>
import { ref } from 'vue'
import { supabase } from '../../../utils/supabase'

const props = defineProps({
  isFormVisible: {
    type: Boolean,
    required: true,
  },
  memberId: {
    type: [Number, String],
    default: null,
  },
  members: {
    type: Array,
    required: true,
  },
})

const emit = defineEmits(['closeForm', 'notify'])
const itemName = ref('')
const itemPrice = ref(null)

const addItem = async () => {
  try {
    const { data, error: itemError } = await supabase
      .from('Items')
      .insert({ name: itemName.value.trim(), price: itemPrice.value, payer_id: props.memberId })
      .select()

    if (itemError) throw itemError

    for (const member of props.members) {
      const { error: consumptionError } = await supabase
        .from('ItemConsumptions')
        .insert({ item_id: data[0].id, member_id: member.id, proportion: 0 })
        .select()

      if (consumptionError) throw consumptionError
    }

    const addedName = itemName.value.trim()
    itemName.value = ''
    itemPrice.value = null
    emit('closeForm')
    emit('notify', `Added ${addedName}`)
  } catch (error) {
    alert(error.message)
  }
}
</script>

<template>
  <div
    v-if="isFormVisible"
    class="fixed inset-0 z-50 flex items-center justify-center p-4"
  >
    <div class="fixed inset-0 bg-ink/45" @click="emit('closeForm')"></div>
    <div class="relative z-10 w-full max-w-md bg-surface rounded-2xl border border-hairline shadow-xl overflow-hidden">
      <div class="px-6 py-4 border-b border-hairline flex items-center justify-between">
        <h3 class="font-serif text-xl font-semibold text-ink">Add expense item</h3>
        <button
          type="button"
          @click="emit('closeForm')"
          class="p-1.5 rounded-lg text-muted hover:text-ink hover:bg-stone cursor-pointer"
        >
          ✕
        </button>
      </div>
      <form @submit.prevent="addItem" class="p-6 space-y-4">
        <div>
          <label for="newItemName" class="block text-xs font-medium text-muted mb-1.5">Description</label>
          <input
            id="newItemName"
            type="text"
            placeholder="e.g. Ferry tickets"
            v-model="itemName"
            required
            class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-hairline text-sm text-ink focus:outline-none focus:border-sage"
          />
        </div>
        <div>
          <label for="newItemPrice" class="block text-xs font-medium text-muted mb-1.5">Amount (€)</label>
          <input
            id="newItemPrice"
            type="number"
            placeholder="48.00"
            v-model="itemPrice"
            min="0"
            step="0.01"
            required
            class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-hairline text-sm text-ink tabular-nums focus:outline-none focus:border-sage"
          />
        </div>
        <div class="flex items-center justify-end gap-2 pt-2">
          <button
            type="button"
            @click="emit('closeForm')"
            class="px-4 py-2 rounded-xl text-sm font-medium text-muted hover:bg-stone cursor-pointer"
          >
            Cancel
          </button>
          <button
            type="submit"
            class="px-4 py-2 rounded-xl text-sm font-medium bg-sage text-white hover:bg-[#415a38] cursor-pointer"
          >
            Save item
          </button>
        </div>
      </form>
    </div>
  </div>
</template>
