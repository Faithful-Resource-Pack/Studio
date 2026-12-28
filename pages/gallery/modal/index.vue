<template>
	<fullscreen-modal v-model="modalOpen" :loading="loading" :title="title" @close="closeModal">
		<template #toolbar>
			<v-btn
				v-if="$root.isAdmin"
				icon
				:title="$root.lang().database.textures.edit_texture"
				:to="`/textures/all/${textureID}`"
			>
				<v-icon>mdi-image-edit</v-icon>
			</v-btn>
			<v-btn
				v-if="$root.isAdmin"
				icon
				:title="$root.lang().database.contributions.edit_contribution"
				:to="`/contributions/${textureID}`"
			>
				<v-icon>mdi-account-edit</v-icon>
			</v-btn>
			<v-btn icon :title="$root.lang().gallery.share" @click="$emit('share', textureID)">
				<v-icon>mdi-share-variant</v-icon>
			</v-btn>
		</template>

		<v-container v-if="error" class="d-flex align-center justify-center flex-grow-1">
			<ascii-error :subtitle="error" :errorCode="errorCode" />
		</v-container>

		<!-- don't vertically center page on mobile so expanders on tall phones don't shift the screen up -->
		<div v-else class="d-flex align-start align-md-center justify-center flex-grow-1">
			<!-- add margins on xl screens (like dashboard) but every other screen uses full width -->
			<div class="d-flex flex-md-row flex-column ma-4 ga-2" style="width: 100%; max-width: 1440px">
				<image-display
					:textureObj="textureObj"
					:loading="loading"
					:packToName="packToName"
					:animated="animated"
					:ignoreList="ignoreList"
				/>

				<!-- grow content to fit dynamic height of images and overflow with scroll -->
				<div
					class="flex-grow-1 ma-3"
					style="position: relative"
					:class="{ 'overflow-y-auto': $vuetify.breakpoint.mdAndUp }"
				>
					<div :style="$vuetify.breakpoint.mdAndUp && 'position: absolute; width: 100%'">
						<!-- sticky header -->
						<v-sheet style="position: sticky; top: 0; z-index: 202" class="mb-2">
							<div :class="{ 'text-center': $vuetify.breakpoint.smAndDown }">
								<h1 class="text-h4">{{ title }}</h1>
								<p class="text--secondary">{{ subtitle }}</p>
							</div>
							<v-alert
								v-if="isIgnored"
								type="info"
								text
								color="primary"
								icon="mdi-information-outline"
								class="mb-2"
							>
								{{ $root.lang().gallery.modal.ignored }}
							</v-alert>
							<v-tabs v-model="selectedTab" :grow="$vuetify.breakpoint.smAndDown">
								<v-tabs-slider />
								<v-tab v-for="tab in tabs" :key="tab.id" :disabled="tab.disabled">
									{{ $root.lang().gallery.modal.tabs[tab.id] }}
								</v-tab>
							</v-tabs>
						</v-sheet>
						<v-tabs-items v-model="selectedTab">
							<v-tab-item v-for="tab in tabs" :key="tab.id">
								<v-skeleton-loader
									v-if="loading"
									type="list-item-avatar-two-line@3"
									class="mx-n4"
								/>
								<texture-tab v-else-if="tab.id === 'texture'" :textureObj="textureObj" />
								<author-tab
									v-else-if="tab.id === 'authors'"
									:contributions="textureObj.contributions"
									:packToName="packToName"
									:idToUser="idToUser"
								/>
								<animation-tab v-else-if="tab.id === 'animation'" :mcmeta="textureObj.mcmeta" />
							</v-tab-item>
						</v-tabs-items>
					</div>
				</div>
			</div>
		</div>
	</fullscreen-modal>
</template>

<script>
import axios from "axios";
import FullscreenModal from "@layouts/fullscreen-modal.vue";
import AsciiError from "@components/ascii-error.vue";

import ImageDisplay from "./image-display.vue";
import TextureTab from "./texture-tab.vue";
import AuthorTab from "./author-tab.vue";
import AnimationTab from "./animation-tab.vue";

export default {
	name: "gallery-modal",
	components: {
		FullscreenModal,
		AsciiError,
		ImageDisplay,
		TextureTab,
		AnimationTab,
		AuthorTab,
	},
	props: {
		value: {
			type: Boolean,
			required: true,
		},
		textureID: {
			type: String,
			required: false,
			default: undefined,
		},
		idToUser: {
			type: Object,
			required: true,
		},
		// saves on duplicate code since it's already in the gallery page
		packToName: {
			type: Object,
			required: true,
		},
		animated: {
			type: Boolean,
			required: false,
			default: true,
		},
		// ignore list provided (already filtered by edition)
		ignoreList: {
			type: Array,
			required: false,
			default: () => [],
		},
	},
	emits: ["input", "close", "share"],
	data() {
		return {
			textureObj: {},
			error: null,
			errorCode: undefined,
			selectedTab: null,
			modalOpen: false,
		};
	},
	methods: {
		closeModal() {
			this.$emit("close");
			this.textureObj = {};
		},
		resetModal() {
			this.textureObj = {};
			this.error = null;
		},
	},
	computed: {
		loading() {
			const hasContent = Object.keys(this.textureObj).length || this.error;
			return !hasContent;
		},
		title() {
			if (this.error) return this.$root.lang().gallery.error_message.search_failed;
			if (this.loading) return this.$root.lang().global.loading;
			return `[#${this.textureID}] ${this.textureObj.texture.name}`;
		},
		subtitle() {
			if (this.error || this.loading) return "";
			return this.textureObj.texture.tags.join(", ");
		},
		isIgnored() {
			if (this.loading) return false;
			const url = Object.values(this.textureObj.urls)[0];
			return this.ignoreList.some((el) => url.includes(el));
		},
		tabs() {
			return [
				{
					id: "texture",
					disabled: false,
				},
				{
					id: "authors",
					// any available contributions can still be shown if exists
					disabled: this.isIgnored && !this.textureObj.contributions.length,
				},
				{
					id: "animation",
					disabled: this.loading || !Object.keys(this.textureObj.mcmeta || {}).length,
				},
			];
		},
	},
	watch: {
		textureID: {
			handler(newValue, oldValue) {
				// doesn't matter if the modal isn't open yet
				if (newValue === oldValue) return;
				if (newValue === undefined) return this.resetModal();

				axios
					.get(
						// way easier to use route params than drill a version prop
						`${this.$root.apiURL}/gallery/modal/${newValue}/${this.$route.params.version || "latest"}`,
					)
					.then((res) => {
						this.textureObj = res.data;
					})
					.catch((err) => {
						console.error(err);
						this.errorCode = err.response?.status;
						this.error =
							err.response.data?.message ||
							err.response.statusText ||
							this.$root.lang().gallery.error_message.search_failed;
					});
			},
			immediate: true,
		},
		loading(nv) {
			if (nv) return;

			if (location.hash) {
				const idx = this.tabs.findIndex(
					(tab) => tab.id === location.hash.slice(1) && !tab.disabled,
				);
				if (idx === -1) location.hash = this.tabs[0].id;
				else this.selectedTab = idx;
			} else {
				location.hash = this.tabs[0].id;
			}
		},
		selectedTab(nv) {
			if (this.loading) return;
			location.hash = this.tabs[nv].id;
		},
		value: {
			handler(n) {
				this.modalOpen = n;
			},
			// has issues if the modal is open on page load otherwise
			immediate: true,
		},
		modalOpen(n) {
			this.$emit("input", n);
		},
	},
};
</script>

<style lang="scss">
$modal-image-size: 160px;

.gallery-modal-texture {
	height: $modal-image-size;
	width: $modal-image-size;
	position: relative;
	background-size: cover;
	background-position: center;
}

.gallery-modal-caption,
.skeleton-caption {
	text-align: center;
	max-width: $modal-image-size;
	font-weight: 500;
	font-size: 1rem;
}

// roughly the average pack length
.skeleton-caption .v-skeleton-loader__bone {
	max-width: 70%;
}

.theme--dark .gallery-modal-texture {
	background: url(/resources/transparency.png) center;
}

.gallery-modal-texture > * {
	position: absolute;
	height: $modal-image-size;
	width: $modal-image-size;
}
</style>
