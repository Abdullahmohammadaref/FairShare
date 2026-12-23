<script setup>
import { ref } from 'vue'
import { supabase } from '../../../utils/supabase'
import { useRoute } from 'vue-router'

const route = useRoute()

const props = defineProps({
  isFormVisible: {
    type: Boolean,
    required: true,
  },
  membersItems: {
    type: Array,
    required: true,
  },
})

const emit = defineEmits(['closeForm', 'notify'])
const memberName = ref('')

const addMember = async () => {
  try {
    const { data, error: memberError } = await supabase
      .from('Members')
      .insert({ name: memberName.value.trim(), room_id: route.params.roomId })
      .select()

    if (memberError) throw memberError

    if (props.membersItems) {
      for (const member of props.membersItems) {
        for (const memberItem of member.memberItems) {
          const { error: consumptionError } = await supabase
            .from('ItemConsumptions')
            .insert({ item_id: memberItem.id, member_id: data[0].id, proportion: 0 })
            .select()

          if (consumptionError) throw consumptionError
        }
      }
    }

    const addedName = memberName.value.trim()
    memberName.value = ''
    emit('closeForm')
    emit('notify', `${addedName} added to room`)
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
        <h3 class="font-serif text-xl font-semibold text-ink">Add member</h3>
        <button
          type="button"
          @click="emit('closeForm')"
          class="p-1.5 rounded-lg text-muted hover:text-ink hover:bg-stone cursor-pointer"
        >
          ✕
        </button>
      </div>
      <form @submit.prevent="addMember" class="p-6 space-y-4">
        <div>
          <label for="newMemberName" class="block text-xs font-medium text-muted mb-1.5">Member name</label>
          <input
            id="newMemberName"
            type="text"
            placeholder="e.g. Sam"
            v-model="memberName"
            required
            class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-hairline text-sm text-ink focus:outline-none focus:border-sage"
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
            Add to room
          </button>
        </div>
      </form>
    </div>
  </div>
</template>
