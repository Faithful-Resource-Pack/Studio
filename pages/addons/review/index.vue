<template>
	<v-container>
		<!-- eslint-disable-next-line vue/no-v-html -->
		<div class="styles" v-html="pageStyles" />

		<reason-modal
			v-model="reasonModalOpen"
			:type="reasonType"
			:color="pageColor"
			@close="closeReasonModal"
		/>

		<div class="d-flex flex-wrap align-center justify-space-between my-4 ga-4">
			<h1 class="text-h4">{{ $root.lang().review.titles.addons }}</h1>
			<v-btn
				color="secondary"
				href="https://faithfulpack.net/addons"
				target="_blank"
				rel="noopener noreferrer"
			>
				<v-icon left>mdi-open-in-new</v-icon>
				{{ $root.lang().review.labels.public_page }}
			</v-btn>
		</div>

		<review-categories :status="status" :categories="categories" :activeColor="pageColor" />
		<div
			class="review-content-container my-2"
			:style="$vuetify.breakpoint.mdAndUp && 'height: 70vh'"
		>
			<!-- empty layout is shared across both mobile and desktop -->
			<v-card v-if="!addonsInStatus.length" class="main-container text-center px-4 py-8">
				<loading-page v-if="loading" />
				<ascii-error v-else :subtitle="$root.lang().review.labels[status]" />
			</v-card>
			<desktop-reviewer
				v-else-if="$vuetify.breakpoint.mdAndUp"
				:color="pageColor"
				:addons="addonsInStatus"
				:authors="authors"
				:packs="packs"
				:status="status"
				:listItemTemplate="listItemTemplate"
				@review="changeStatus"
			/>
			<mobile-reviewer
				v-else
				:addons="addonsInStatus"
				:authors="authors"
				:packs="packs"
				:status="status"
				:listItemTemplate="listItemTemplate"
				@review="changeStatus"
			/>
		</div>
	</v-container>
</template>

<script>
import axios from "axios";

import AsciiError from "@components/ascii-error.vue";
import LoadingPage from "@layouts/loading-page.vue";

import ReviewCategories from "./review-categories.vue";
import DesktopReviewer from "./desktop-reviewer.vue";
import MobileReviewer from "./mobile-reviewer.vue";
import ReasonModal from "./reason-modal.vue";

import { generatePageStyles } from "@helpers/colors.js";

export default {
	name: "addon-review-page",
	components: {
		AsciiError,
		LoadingPage,
		ReviewCategories,
		DesktopReviewer,
		MobileReviewer,
		ReasonModal,
	},
	data() {
		return {
			pageColor: "yellow darken-3",
			pageStyles: "",
			textColorOnPage: "white--text",
			addons: {
				pending: [],
				approved: [],
				denied: [],
				archived: [],
			},
			colors: {
				pending: "yellow",
				approved: "green",
				denied: "red",
				archived: "grey",
			},
			icons: {
				pending: "mdi-clock",
				approved: "mdi-check-circle",
				denied: "mdi-close-circle",
				archived: "mdi-archive",
			},
			loading: true,
			authors: [],
			packs: [],
			reasonModalOpen: false,
			reasonModalId: {},
			reasonType: "denied",
			status: "pending",
		};
	},
	methods: {
		changeStatus(id, status) {
			// cool trick to reuse the same event when deleting addons
			if (status === "deleted") return this.onAddonStatusChange();

			switch (status) {
				case "approved":
					return this.reviewAddon(id, status);
				// both go through the same popup
				case "denied":
				case "archived":
					return this.openReasonModal(id, status);
			}
		},
		reviewAddon(id, status, reason = null) {
			if (!this.$root.isLoggedIn) return;

			const data = { status, reason };
			this.$root
				.wrapSnackbar(
					axios.put(`${this.$root.apiURL}/addons/${id}/review`, data, this.$root.apiOptions),
				)
				.then(() => this.onAddonStatusChange());
		},
		onAddonStatusChange() {
			this.loading = true;

			// focused addon is no longer in the same status list so remove the param and reload
			this.$router.push({ query: { ...this.$route.query, id: undefined } });
			this.getAddons();
		},
		openReasonModal(addon, reasonType = "denied") {
			this.reasonType = reasonType;
			this.reasonModalOpen = true;
			this.reasonModalId = addon;
		},
		closeReasonModal(success = false, reason) {
			if (success) this.reviewAddon(this.reasonModalId, this.reasonType, reason);
		},
		async getAddons() {
			const res = await axios.get(`${this.$root.apiURL}/addons/raw`, this.$root.apiOptions);
			const addons = Object.values(res.data).sort((a, b) => {
				if (a.last_updated && b.last_updated) return b.last_updated - a.last_updated;

				// if there's An Update Date it's automatically newer
				if (a.last_updated) return -1;
				if (b.last_updated) return 1;

				// no info to go off, just compare ids
				return b.id - a.id;
			});

			for (const status of Object.keys(this.addons))
				this.addons[status] = addons.filter((f) => f.approval.status === status);

			this.loading = false;
		},
		getAuthors() {
			axios.get(`${this.$root.apiURL}/users/names`).then((res) => {
				this.authors = res.data;
			});
		},
		getPacks() {
			axios.get(`${this.$root.apiURL}/packs/search?tag=addons`).then((res) => {
				this.packs = res.data;
			});
		},
		// shared across desktop/mobile
		listItemTemplate(a) {
			return {
				key: String(a.id),
				primary: a.name,
				secondary: a.last_updated
					? this.$root.formatDate(a.last_updated)
					: this.$root.lang().review.addon.titles.unknown_update,
			};
		},
	},
	computed: {
		addonsInStatus() {
			if (!this.addons || !(this.status in this.addons)) return [];
			return this.addons[this.status];
		},
		categories() {
			return Object.entries(this.addons).map(([category, addons], i) => ({
				key: category,
				label: this.$root.lang().review.titles[category],
				color: this.colors[category],
				icon: this.icons[category],
				count: addons.length,
			}));
		},
	},
	watch: {
		// since we route updates through urls, query params are used as the single source of truth
		"$route.query.status": {
			handler(n) {
				if (n !== undefined && Object.keys(this.addons).includes(n)) this.status = n;
				// if status is malformed or doesn't exist, always add it
				else this.$router.push({ query: { ...this.$route.query, status: this.status } });
			},
			immediate: true,
		},
	},
	mounted() {
		this.pageStyles = generatePageStyles(this.pageColor);

		Promise.all([this.getAuthors(), this.getPacks(), this.getAddons()]).catch((err) => {
			console.error(err);
			this.$root.showSnackbar(err, "error");
		});
	},
};
</script>

<style lang="scss">
// make sure all children take up the same space
.review-content-container > * {
	width: 100%;
	height: 100%;
}

// white text on yellow background is completely illegible
.theme--dark .yellow.darken-3,
.theme--dark .yellow.darken-3 .v-list-item__title {
	color: rgba(0, 0, 0, 0.87);
}
.theme--dark .yellow.darken-3 .v-list-item__subtitle {
	color: rgba(0, 0, 0, 0.6);
}
</style>
