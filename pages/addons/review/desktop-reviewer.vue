<template>
	<div class="d-flex ga-2">
		<review-list
			v-model="addonId"
			:items="listItems"
			:status="status"
			:activeColor="color"
			style="width: 256px"
		/>
		<div class="d-flex flex-column" style="width: calc(100% - 256px)">
			<template v-if="selectedAddon">
				<v-card class="main-container flex-grow-1 overflow-y-auto overflow-x-hidden">
					<addon-panel
						:addon="selectedAddon"
						:files="files"
						:authors="authors"
						:packs="packs"
						@delete="$emit('review', addonId, 'deleted')"
					/>
				</v-card>
				<v-card class="main-container mt-2">
					<addon-status
						:addon="selectedAddon"
						:authors="authors"
						@review="(status) => $emit('review', addonId, status)"
					/>
				</v-card>
			</template>
			<v-card v-else class="main-container flex-grow-1">
				<ascii-error :subtitle="$root.lang().review.labels.no_selection" />
			</v-card>
		</div>
	</div>
</template>

<script>
import axios from "axios";

import ReviewList from "./review-list.vue";
import AddonPanel from "./addon-panel.vue";
import AddonStatus from "./addon-status.vue";
import AsciiError from "@components/ascii-error.vue";

export default {
	name: "desktop-reviewer",
	components: {
		ReviewList,
		AddonPanel,
		AddonStatus,
		AsciiError,
	},
	props: {
		color: {
			type: String,
			required: false,
			default: "primary",
		},
		addons: {
			type: Array,
			required: true,
		},
		status: {
			type: String,
			required: true,
		},
		authors: {
			type: Array,
			required: true,
		},
		packs: {
			type: Array,
			required: false,
			default: () => [],
		},
		listItemTemplate: {
			type: Function,
			required: true,
		},
	},
	emits: ["review"],
	data() {
		return {
			addonId: undefined,
			files: [],
		};
	},
	methods: {
		getFiles(id) {
			this.files = [];
			axios.get(`${this.$root.apiURL}/addons/${id}/files`, this.$root.apiOptions).then((res) => {
				this.files = res.data;
			});
		},
	},
	computed: {
		selectedAddon() {
			return this.addons.find((a) => a.id === this.addonId);
		},
		listItems() {
			return this.addons.map(this.listItemTemplate);
		},
	},
	watch: {
		"$route.query.id": {
			handler(n) {
				if (n !== undefined || this.addons.some((a) => a.id === n)) {
					this.addonId = n;
					return this.getFiles(n);
				}
				this.$router.push({ query: { ...this.$route.query, id: this.addons[0].id } });
			},
			immediate: true,
		},
	},
};
</script>
