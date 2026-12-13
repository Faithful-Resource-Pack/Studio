<template>
	<!-- vuetify 2 forces you to track accordions by index instead of a key-like property -->
	<v-expansion-panels v-model="selectedIndex" accordion>
		<v-expansion-panel
			v-for="{ primary, secondary, key } in listItems"
			:key="key"
			:ref="`panel-${key}`"
			class="review-expansion-panel"
			rounded
			@change="onSelect(key)"
		>
			<v-expansion-panel-header expand-icon="mdi-menu-down">
				<v-list-item class="flex-column align-start px-0" style="min-height: 0px">
					<v-list-item-title class="align-self-start">{{ primary }}</v-list-item-title>
					<v-list-item-subtitle>{{ secondary }}</v-list-item-subtitle>
				</v-list-item>
			</v-expansion-panel-header>
			<v-expansion-panel-content>
				<v-divider class="my-4" />
				<addon-panel
					v-if="selectedAddon"
					class="ma-n4"
					:addon="selectedAddon"
					:files="files"
					:authors="authors"
					:packs="packs"
					@delete="$emit('review', selectedAddon.id, 'deleted')"
				/>
				<v-divider class="my-4" />
				<addon-status
					v-if="selectedAddon"
					class="pa-0"
					:addon="selectedAddon"
					:authors="authors"
					@review="(status) => $emit('review', selectedAddon.id, status)"
				/>
			</v-expansion-panel-content>
		</v-expansion-panel>
	</v-expansion-panels>
</template>

<script>
import axios from "axios";

import AddonPanel from "./addon-panel.vue";
import AddonStatus from "./addon-status.vue";

export default {
	name: "mobile-reviewer",
	components: {
		AddonPanel,
		AddonStatus,
	},
	props: {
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
			selectedIndex: undefined,
			files: [],
		};
	},
	methods: {
		onSelect(id) {
			// interpret clicking on an open accordion as closing it/removing the param
			this.$router.push({
				query: { ...this.$route.query, id: this.selectedAddon?.id === id ? undefined : id },
			});
		},
		getFiles(id) {
			this.files = [];
			axios.get(`${this.$root.apiURL}/addons/${id}/files`, this.$root.apiOptions).then((res) => {
				this.files = res.data;
			});
		},
		scrollPanel(id) {
			this.$refs[`panel-${id}`][0].$el.scrollIntoView({ behavior: "smooth", block: "center" });
		},
	},
	computed: {
		selectedAddon() {
			return this.addons[this.selectedIndex];
		},
		listItems() {
			return this.addons.map(this.listItemTemplate);
		},
	},
	watch: {
		"$route.query.id": {
			handler(n) {
				// undefined is allowed unlike desktop layout
				if (n === undefined) {
					this.selectedIndex = undefined;
					return;
				}
				if (this.addons.some((a) => a.id === n)) {
					this.selectedIndex = this.addons.findIndex((a) => a.id === n);
					this.getFiles(n);

					// wait until opening animation is finished (looks better)
					return setTimeout(() => this.scrollPanel(n), 200);
				}
				this.$router.push({ query: { ...this.$route.query, id: undefined } });
			},
			immediate: true,
		},
	},
};
</script>
