<template>
	<!-- overflow wraps buttons to bottom right with text above, no reason cuts top/bottom padding -->
	<v-card-text
		class="d-flex align-center"
		:class="[wrapButtons ? 'flex-column ga-2' : 'ga-4', !hasReason && 'py-2']"
	>
		<div :class="{ 'align-self-start': wrapButtons }">
			<h2 class="uppercase text--primary">{{ title.replace("%s", username) }}</h2>
			<!-- remove gap between title and description if it's like two words -->
			<p
				v-if="hasReason"
				class="text--secondary text-pre-line mb-0"
				:class="{ 'mt-2': longReason }"
			>
				<template v-if="reason">{{ reason }}</template>
				<i v-else>{{ $root.lang().review.addon.labels.no_reason }}</i>
			</p>
		</div>
		<v-spacer />
		<v-card-actions class="form-actions flex-sm-nowrap" :class="{ 'align-self-end': wrapButtons }">
			<v-btn
				v-for="button in buttons"
				:key="button.status"
				text
				:color="button.color"
				:disabled="status === button.status"
				@click="$emit('review', button.status)"
			>
				{{ $root.lang().global.btn[button.label] }}
			</v-btn>
		</v-card-actions>
	</v-card-text>
</template>

<script>
const LONG_REASON_THRESHOLD = 160;

export default {
	name: "addon-status",
	props: {
		addon: {
			type: Object,
			required: true,
		},
		authors: {
			type: Array,
			required: true,
		},
	},
	emits: ["review"],
	data() {
		return {
			buttons: [
				{
					label: "approve",
					status: "approved",
					color: "green",
				},
				{
					label: "deny",
					status: "denied",
					color: "red",
				},
				{
					label: "archive",
					status: "archived",
					// default white/black for archive button (gray has bad text contrast)
					color: undefined,
				},
			],
		};
	},
	computed: {
		status() {
			return this.addon.approval?.status;
		},
		hasReason() {
			return this.status !== "approved";
		},
		longReason() {
			return this.hasReason && this.reason && this.reason.length > LONG_REASON_THRESHOLD;
		},
		wrapButtons() {
			return this.$vuetify.breakpoint.smAndDown || this.longReason;
		},
		reason() {
			return this.addon.approval?.reason;
		},
		username() {
			// straight up doesn't exist
			if (!this.addon.approval || !this.addon.approval.reviewer) return "Herobrine";
			const reviewer = this.authors.find((c) => c.id === this.addon.approval.reviewer);
			if (reviewer?.username) return reviewer.username;
			return `${this.$root.lang().database.anonymous} (${this.addon.approval.reviewer})`;
		},
		title() {
			switch (this.status) {
				case "pending":
					return this.$root.lang().review.addon.labels.update_reason;
				case "approved":
					return this.$root.lang().review.addon.labels.approved_by;
				case "denied":
					return this.$root.lang().review.addon.labels.denied_by;
				case "archived":
					return this.$root.lang().review.addon.labels.archived_by;
			}
			return this.$root.lang().review.addon.labels.unknown_status.replace("%s", this.status);
		},
	},
};
</script>
