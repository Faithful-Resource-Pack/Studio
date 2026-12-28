<template>
	<div>
		<div
			ref="image-container"
			class="d-flex flex-column ga-4"
			:class="{
				'gallery-image-reel': $vuetify.breakpoint.smAndDown,
				'gallery-image-reel-mobile': $vuetify.breakpoint.xsOnly,
			}"
		>
			<template v-if="loading">
				<div v-for="group in skeletonGroups" :key="group[0]" class="d-flex flex-row ga-4">
					<div v-for="pack in group" :key="pack">
						<v-skeleton-loader type="image" class="gallery-modal-skeleton" />
						<v-skeleton-loader type="text" class="skeleton-caption d-flex justify-center mt-2" />
					</div>
				</div>
			</template>
			<template v-else>
				<div v-for="group in imageGroups" :key="group[0].id" class="d-flex flex-row ga-4">
					<div v-for="pack in group" :key="pack.id">
						<gallery-image
							:id="pack.name"
							:ref="`image-${pack.name}`"
							modal
							:src="pack.image"
							:alt="partialImageAlt.replace('%PACK%', pack.name)"
							:textureID="textureObj.texture.id"
							:ignoreList="ignoreList"
							:animated="animated"
							:mcmeta="textureObj.mcmeta"
							@click="openFullscreenPreview(pack.image)"
							@loaded="countLoaded"
						>
							<p>{{ $root.lang().gallery.error_message.texture_not_done }}</p>
						</gallery-image>
						<div class="gallery-modal-caption mt-1">
							{{ pack.displayName }}
						</div>
					</div>
				</div>
			</template>
		</div>

		<delimiter-dots
			v-if="$vuetify.breakpoint.xsOnly"
			v-model="scrolledPack"
			:packs="packs[0]"
			:disabled="loading"
			size="16px"
			@click="scrollTo"
		/>
		<fullscreen-preview v-model="previewOpen" :src="clickedImage" :aspect-ratio="1 / 1" texture />
	</div>
</template>

<script>
import FullscreenPreview from "@components/fullscreen-preview.vue";
import GalleryImage from "../gallery-image.vue";
import DelimiterDots from "./delimiter-dots.vue";

const PACK_GRID_ORDER = [
	["default", "faithful_32x", "faithful_64x"],
	["default", "classic_faithful_32x_jappa", "classic_faithful_64x_jappa"],
	["progart", "classic_faithful_32x", "classic_faithful_64x"],
];

const PACK_SLIDER_ORDER = [
	"default",
	"progart",
	"faithful_32x",
	"faithful_64x",
	"classic_faithful_32x",
	"classic_faithful_64x",
	"classic_faithful_32x_jappa",
	"classic_faithful_64x_jappa",
];

export default {
	name: "image-display",
	components: {
		GalleryImage,
		FullscreenPreview,
		DelimiterDots,
	},
	props: {
		loading: {
			type: Boolean,
			required: false,
			default: false,
		},
		textureObj: {
			type: Object,
			required: true,
		},
		packToName: {
			type: Object,
			required: true,
		},
		animated: {
			type: Boolean,
			required: false,
			default: true,
		},
		ignoreList: {
			type: Array,
			required: false,
			default: () => [],
		},
	},
	data() {
		return {
			observer: null,
			clickedImage: "",
			previewOpen: false,
			loadedTimeout: undefined,
			scrolledPack: PACK_SLIDER_ORDER[0],
		};
	},
	methods: {
		countLoaded(loaded) {
			// if image errored ignore it
			if (!loaded) return;

			// reset the other frames until synced
			clearTimeout(this.loadedTimeout);
			this.loadedTimeout = setTimeout(() => {
				const childrenRefs = Object.values(this.$refs).filter((ref) => ref && ref.reset);
				Promise.all(childrenRefs.flatMap((ref) => ref.reset()));
			}, 100);
		},
		openFullscreenPreview(url) {
			this.clickedImage = url;
			this.previewOpen = true;
		},
		scrollTo(pack) {
			const matchingImage = this.$refs[`image-${pack}`]?.[0];
			if (!matchingImage) return;
			matchingImage.$el.scrollIntoView({
				behavior: "smooth",
				block: "nearest",
				inline: "center",
			});
		},
	},
	computed: {
		packs() {
			return this.$vuetify.breakpoint.smAndDown ? [PACK_SLIDER_ORDER] : PACK_GRID_ORDER;
		},
		skeletonGroups() {
			return this.packs.map((group) => group.map(() => crypto.randomUUID()));
		},
		imageGroups() {
			if (this.loading) return [];

			return this.packs.map((group) =>
				group.map((pack) => ({
					id: crypto.randomUUID(),
					name: pack,
					displayName: this.packToName[pack]?.name || pack,
					image: this.textureObj.urls[pack],
				})),
			);
		},
		// static portion of image alt text (replace %PACK% inline)
		partialImageAlt() {
			const base = this.$root.lang().gallery.modal.image_alt_text;
			return base.replace("%NAME%", this.textureObj.texture.name);
		},
	},
	watch: {
		imageGroups() {
			this.$nextTick(() => {
				for (const ref of Object.values(this.$refs).filter((r) => Array.isArray(r)))
					this.observer.observe(ref[0].$el);
			});
		},
	},
	mounted() {
		this.observer = new IntersectionObserver((entries) => {
			const entry = entries.find((e) => e.isIntersecting);
			if (entry) this.scrolledPack = entry.target.id;
		});
	},
};
</script>

<style lang="scss">
// this looked pretty good to me but it's completely arbitrary and can be changed
$image-mobile-margin: 15vw;

:root {
	--modal-image-size: 160px;
	@media screen and (max-width: 600px) {
		--modal-image-size: calc(100vw - (#{$image-mobile-margin} * 2));
	}
}

.gallery-image-reel {
	overflow-x: auto;
	margin: 12px;
	// https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Scroll_snap/Basic_concepts
	scroll-snap-type: x mandatory;
}

// set margins using sass variables
.gallery-image-reel-mobile {
	margin: calc($image-mobile-margin / 2) $image-mobile-margin 0 $image-mobile-margin;
}

.gallery-modal-texture,
.gallery-modal-skeleton {
	height: var(--modal-image-size);
	width: var(--modal-image-size);
	position: relative;
	background-size: cover;
	background-position: center;
	scroll-snap-align: start;
}

.theme--dark .gallery-modal-texture {
	background: url(/resources/transparency.png) center / 100% no-repeat;
}

.gallery-modal-texture > *,
.gallery-modal-skeleton > * {
	position: absolute;
	height: var(--modal-image-size);
	width: var(--modal-image-size);
}

.gallery-modal-caption,
.skeleton-caption {
	text-align: center;
	max-width: var(--modal-image-size);
	font-weight: 500;
	font-size: 1rem;
}

// roughly the average pack length
.skeleton-caption .v-skeleton-loader__bone {
	max-width: 70%;
}
</style>
