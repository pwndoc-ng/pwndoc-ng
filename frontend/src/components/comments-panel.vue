<template>
  <!-- Review comments of the audit: filters, tour (previous/next), threads -->
  <div class="comments-panel column no-wrap full-height relative-position">
    <!-- Edge of the panel: drag it (or arrow keys) to change the width of the panel, double click for the default width -->
    <div
      class="comments-panel__resize"
      role="separator"
      aria-orientation="vertical"
      tabindex="0"
      :aria-label="$t('comments.resize')"
      :title="$t('comments.resize')"
      :aria-valuenow="store.panelWidth"
      :aria-valuemin="panelLimits.min"
      :aria-valuemax="panelLimits.max"
      @pointerdown="startResize"
      @dblclick="store.setPanelWidth(panelLimits.default)"
      @keydown.left.prevent="store.setPanelWidth(store.panelWidth + RESIZE_STEP)"
      @keydown.right.prevent="store.setPanelWidth(store.panelWidth - RESIZE_STEP)"
    />
    <q-toolbar class="bg-grey-2 text-grey-9">
      <q-icon name="mdi-comment-text-multiple-outline" size="sm" />
      <q-toolbar-title class="text-subtitle1">
        {{ $t('comments.title') }}
        <q-badge v-if="store.openCount()" color="orange-8" rounded class="q-ml-xs">{{ store.openCount() }}</q-badge>
      </q-toolbar-title>
      <q-btn flat round dense icon="close" @click="store.panelOpen = false" />
    </q-toolbar>

    <div class="q-px-sm q-pt-sm row items-center q-gutter-sm">
      <q-btn-toggle
        v-model="store.status"
        dense
        no-caps
        unelevated
        size="sm"
        toggle-color="primary"
        :options="[
          { label: $t('comments.open'), value: 'open' },
          { label: $t('comments.resolved'), value: 'resolved' },
          { label: $t('comments.all'), value: 'all' }
        ]"
      />
      <q-toggle v-model="store.onlyMine" dense size="sm" :label="$t('comments.mine')" />
    </div>

    <!-- Tour of the comments -->
    <div class="q-px-sm row items-center no-wrap">
      <q-btn flat dense round icon="chevron_left" :aria-label="$t('comments.previous')" :disable="!list.length" @click="store.move(-1)">
        <q-tooltip :delay="500">{{ $t('comments.previous') }}</q-tooltip>
      </q-btn>
      <div class="text-caption text-grey-8 q-mx-xs">{{ position }}</div>
      <q-btn flat dense round icon="chevron_right" :aria-label="$t('comments.next')" :disable="!list.length" @click="store.move(1)">
        <q-tooltip :delay="500">{{ $t('comments.next') }}</q-tooltip>
      </q-btn>
      <q-space />
      <q-chip
        v-if="store.targetFilter"
        dense
        removable
        color="blue-1"
        text-color="primary"
        class="ellipsis"
        style="max-width: 200px"
        @remove="clearTargetFilter"
      >
        {{ store.fieldLabel(store.targetFilter) }}
      </q-chip>
    </div>
    <q-separator />

    <!-- New comment -->
    <div v-if="store.draft" class="q-pa-sm bg-orange-1">
      <div class="text-caption text-grey-8 ellipsis">
        {{ $t('comments.newComment') }} : {{ store.locationLabel(store.draft.target) }} › {{ store.fieldLabel(store.draft.target) }}
      </div>
      <div v-if="store.draft.quote" class="comment-quote q-my-xs">« {{ store.draft.quote.exact }} »</div>
      <div v-if="store.draft.image" class="comment-quote q-my-xs"><q-icon name="image" /> {{ store.draft.image.alt || $t('comments.image') }}</div>
      <q-input
        v-model="draftText"
        type="textarea"
        autogrow
        dense
        outlined
        autofocus
        bg-color="white"
        :placeholder="$t('comments.placeholder')"
        @keydown.ctrl.enter="createComment"
        @keydown.meta.enter="createComment"
      />
      <div class="row justify-end q-gutter-sm q-mt-xs">
        <q-btn flat dense no-caps :label="$t('btn.cancel')" @click="store.draft = null" />
        <q-btn color="orange-8" unelevated dense no-caps :label="$t('comments.add')" :disable="!draftText.trim()" :loading="creating" @click="createComment" />
      </div>
    </div>

    <!-- Content as wide as the panel (Quasar sizes it to its widest line): long titles end with an ellipsis, long words
         of the quotes wrap, and the buttons on the right stay visible without a horizontal scroll -->
    <q-scroll-area class="col" :content-style="fitWidth" :content-active-style="fitWidth">
      <div v-if="!list.length" class="q-pa-md text-grey-7">{{ $t('comments.none') }}</div>
      <template v-for="group of groups" :key="group.key">
        <div class="text-caption text-weight-bold text-grey-8 q-px-sm q-pt-sm ellipsis">{{ group.label }}</div>
        <q-card
          v-for="comment of group.comments"
          :key="comment._id"
          flat
          bordered
          class="q-ma-sm comment-card"
          :class="{ 'comment-card--active': comment._id === store.activeId, 'comment-card--resolved': comment.resolved }"
          @click="store.select(comment)"
        >
          <q-card-section class="q-pa-sm">
            <div class="row items-center no-wrap">
              <div class="text-caption text-primary ellipsis col">{{ store.fieldLabel(comment.target) }}</div>
              <q-chip v-if="comment.resolved" dense size="sm" color="green-1" text-color="green-9" icon="check">{{ $t('comments.resolvedState') }}</q-chip>
            </div>
            <div v-if="comment.quote" class="comment-quote q-my-xs" :class="{ 'comment-quote--outdated': store.isOutdated(comment) }">
              « {{ comment.quote.exact }} »
            </div>
            <div v-if="comment.image" class="comment-quote q-my-xs" :class="{ 'comment-quote--outdated': store.isOutdated(comment) }">
              <q-icon name="image" /> {{ comment.image.alt || $t('comments.image') }}
            </div>
            <q-badge v-if="store.isOutdated(comment)" color="grey-6" class="q-mb-xs">{{ $t('comments.textChanged') }}</q-badge>
            <div class="comment-text">{{ comment.text }}</div>
            <div class="text-caption text-grey-7 q-mt-xs">
              {{ author(comment.author) }} · {{ date(comment.createdAt) }}
              <span v-if="comment.replies.length && comment._id !== store.activeId"> · {{ $t('comments.repliesCount', { count: comment.replies.length }) }}</span>
            </div>
          </q-card-section>

          <!-- Thread of the selected comment -->
          <template v-if="comment._id === store.activeId">
            <q-separator />
            <q-card-section class="q-pa-sm" @click.stop>
              <div v-for="reply of comment.replies" :key="reply._id" class="q-mb-sm comment-reply">
                <div class="comment-text">{{ reply.text }}</div>
                <div class="text-caption text-grey-7">{{ author(reply.author) }} · {{ date(reply.createdAt) }}</div>
              </div>
              <div v-if="comment.resolved && comment.resolvedBy" class="text-caption text-green-9 q-mb-sm">
                {{ $t('comments.resolvedBy', { name: author(comment.resolvedBy) }) }}
              </div>
              <q-input
                v-model="replyText"
                type="textarea"
                autogrow
                dense
                outlined
                :placeholder="$t('comments.replyPlaceholder')"
                @keydown.ctrl.enter="reply(comment)"
                @keydown.meta.enter="reply(comment)"
              />
              <div class="row items-center q-gutter-xs q-mt-xs">
                <q-btn v-if="store.canDelete(comment)" flat dense round color="negative" icon="delete_outline" @click="remove(comment)">
                  <q-tooltip :delay="500">{{ $t('btn.delete') }}</q-tooltip>
                </q-btn>
                <q-space />
                <q-btn
                  v-if="store.canResolve(comment)"
                  flat
                  dense
                  no-caps
                  :color="comment.resolved ? 'grey-8' : 'green'"
                  :icon="comment.resolved ? 'replay' : 'check'"
                  :label="comment.resolved ? $t('comments.reopen') : $t('comments.resolve')"
                  @click="toggleResolved(comment, $event)"
                />
                <q-btn color="primary" unelevated dense no-caps :label="$t('comments.reply')" :disable="!replyText.trim()" :loading="replying" @click="reply(comment)" />
              </div>
            </q-card-section>
          </template>
        </q-card>
      </template>
    </q-scroll-area>
  </div>
</template>

<script>
import { defineComponent } from 'vue'
import { Dialog, date } from 'quasar'

import { $t } from '@/boot/i18n'
import { PANEL_WIDTH } from '@/services/comments'

const FIT_WIDTH = { width: '100%' }
const RESIZE_STEP = 20 // Pixels per arrow key on the edge of the panel

export default defineComponent({
  name: 'CommentsPanel',

  inject: {
    store: { from: 'auditComments' },
  },

  created() {
    // Constants (not reactive)
    this.fitWidth = FIT_WIDTH
    this.panelLimits = PANEL_WIDTH
    this.RESIZE_STEP = RESIZE_STEP
  },

  beforeUnmount() {
    if (this.endResize) this.endResize()
  },

  data() {
    return {
      draftText: '',
      replyText: '',
      // Requests pending (the text is cleared at the answer): a double click sends the comment or the reply once
      creating: false,
      replying: false,
    }
  },

  computed: {
    list() {
      return this.store.filtered()
    },
    // Comments grouped by commented element (general information, network, each finding, each section)
    groups() {
      const groups = []
      this.list.forEach((comment) => {
        const target = comment.target
        const key = [target.kind, target.findingId || target.sectionId || ''].join(':')
        let group = groups.find((g) => g.key === key)
        if (!group) {
          group = { key, label: this.store.locationLabel(target), comments: [] }
          groups.push(group)
        }
        group.comments.push(comment)
      })
      return groups
    },
    position() {
      const index = this.list.findIndex((c) => c._id === this.store.activeId)
      return index < 0 ? `${this.list.length}` : `${index + 1} / ${this.list.length}`
    },
  },

  watch: {
    'store.activeId'() {
      this.replyText = ''
    },
    'store.draft'(value) {
      if (!value) this.draftText = ''
    },
  },

  methods: {
    // Drag of the edge of the panel, on its left: moved to the left, the panel widens. The pointer is captured by the
    // edge, so the drag goes on over the editors of the page. Width kept in the browser at the end of the drag
    startResize(event) {
      if (event.button !== 0) return
      if (this.endResize) this.endResize() // Drag whose end was lost
      event.preventDefault()
      const handle = event.currentTarget
      const startX = event.clientX
      const startWidth = this.store.panelWidth
      const move = (e) => this.store.setPanelWidth(startWidth + startX - e.clientX, false)
      this.endResize = () => {
        handle.removeEventListener('pointermove', move)
        handle.removeEventListener('pointerup', this.endResize)
        handle.removeEventListener('pointercancel', this.endResize)
        document.body.classList.remove('comments-panel-resizing')
        this.endResize = null
        this.store.setPanelWidth(this.store.panelWidth)
      }
      if (handle.setPointerCapture && event.pointerId !== undefined) handle.setPointerCapture(event.pointerId)
      handle.addEventListener('pointermove', move)
      handle.addEventListener('pointerup', this.endResize)
      handle.addEventListener('pointercancel', this.endResize)
      document.body.classList.add('comments-panel-resizing')
    },

    async createComment() {
      if (this.creating || !this.draftText.trim()) return
      this.creating = true
      try {
        if (await this.store.create(this.draftText))
          this.draftText = ''
      }
      finally {
        this.creating = false
      }
    },

    async reply(comment) {
      if (this.replying || !this.replyText.trim()) return
      this.replying = true
      try {
        if (await this.store.reply(comment, this.replyText))
          this.replyText = ''
      }
      finally {
        this.replying = false
      }
    },

    // Second click of a double click (MouseEvent.detail 2) ignored: once the first request answered, the button is the
    // opposite action (reopen / resolve) at the same place
    toggleResolved(comment, event) {
      if (event && event.detail > 1) return
      this.store.setResolved(comment, !comment.resolved)
    },

    remove(comment) {
      Dialog.create({
        title: $t('msg.confirmSuppression'),
        message: $t('comments.deleteConfirm'),
        ok: { label: $t('btn.confirm'), color: 'negative' },
        cancel: { label: $t('btn.cancel'), color: 'white' },
      }).onOk(() => this.store.remove(comment))
    },

    clearTargetFilter() {
      this.store.targetFilter = null
      this.store.draft = null
    },

    author(user) {
      if (!user) return '?'
      const name = [user.firstname, user.lastname].filter((e) => e).join(' ')
      return name || user.username
    },

    date(value) {
      return value ? date.formatDate(value, 'DD/MM/YYYY HH:mm') : ''
    },
  },
})
</script>

<style>
.comments-panel .comment-card {
  cursor: pointer;
}

.comments-panel__resize {
  position: absolute;
  top: 0;
  bottom: 0;
  left: 0;
  width: 6px;
  z-index: 2;
  cursor: col-resize;
  touch-action: none;
}

.comments-panel__resize:hover,
.comments-panel__resize:focus-visible,
.comments-panel-resizing .comments-panel__resize {
  outline: none;
  background-color: var(--q-primary);
  opacity: 0.5;
}

/* Drag of the edge of the panel: no text selected meanwhile */
body.comments-panel-resizing {
  cursor: col-resize;
  user-select: none;
}

.comments-panel .comment-card--active {
  border-color: #ff9800;
  box-shadow: 0 0 0 1px #ff9800;
}

.comments-panel .comment-card--resolved {
  opacity: 0.75;
}

.comment-quote {
  font-style: italic;
  color: #616161;
  border-left: 3px solid #ffa000;
  padding-left: 6px;
  white-space: pre-line;
  overflow-wrap: anywhere; /* URLs, payloads */
  max-height: 4.5em;
  overflow: hidden;
}

.comment-quote--outdated {
  text-decoration: line-through;
  border-left-color: #9e9e9e;
}

.comment-text {
  white-space: pre-line;
  word-break: break-word;
}

.comment-reply {
  border-left: 2px solid #e0e0e0;
  padding-left: 6px;
}

/* Element shown after navigating to a comment */
.comment-focus {
  animation: comment-focus 1.6s ease-out;
  border-radius: 4px;
}

@keyframes comment-focus {
  0% { box-shadow: 0 0 0 4px rgba(255, 152, 0, 0.9); }
  100% { box-shadow: 0 0 0 14px rgba(255, 152, 0, 0); }
}
</style>
