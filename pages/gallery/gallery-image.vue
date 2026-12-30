<template>
	<div class="gallery-image-container">
		<gallery-animation
			v-if="exists && playAnimations && isAnimated"
			ref="animation"
			class="gallery-image"
			:src="imageURL"
			:mcmeta="mcmeta"
			:isTiled="imageURL.includes('_flow')"
			@click="$emit('click')"
			@error="onTextureMissing"
			@loaded="(loaded) => $emit('loaded', loaded)"
		/>
		<img
			v-else-if="exists"
			class="gallery-image"
			:src="imageURL"
			:alt="alt"
			@click="$emit('click')"
			@error="onTextureMissing"
		/>
		<div v-else class="not-done d-flex flex-column align-center justify-center text-center pa-2">
			<!-- h2 is most semantic (h1 is page title for both grid/modal) -->
			<h3 class="not-done-id">#{{ texture.id }}</h3>

			<!-- https://stackoverflow.com/a/6316913/20327257, replace to be done inline for some reason -->
			<span class="not-done-description">
				{{ notDoneString.replace("%s", texture.name.replace(/_/g, "_&#8203;")) }}
			</span>
		</div>
	</div>
</template>

<script>
import GalleryAnimation from "./gallery-animation.vue";

export default {
	name: "gallery-image",
	components: {
		GalleryAnimation,
	},
	props: {
		src: {
			type: String,
			required: true,
		},
		alt: {
			type: String,
			required: false,
			default: "",
		},
		texture: {
			type: Object,
			required: true,
		},
		playAnimations: {
			type: Boolean,
			required: false,
			default: true,
		},
		mcmeta: {
			type: Object,
			required: false,
			default: null,
		},
		// saves a request on every gallery image to provide it once
		ignoreList: {
			type: Array,
			required: false,
			default: () => [],
		},
	},
	emits: ["click", "loaded"],
	data() {
		return {
			exists: true,
			imageURL: this.src,
		};
	},
	methods: {
		onTextureMissing() {
			// fall back to default if ignored (simulates default behavior)
			if (this.isIgnored)
				this.imageURL = `${this.$root.apiURL}/textures/${this.texture.id}/url/default/latest`;
			// if not ignored, texture hasn't been made
			else this.exists = false;
		},
		reset() {
			this.$refs.animation?.resetCurrentTick();
		},
	},
	computed: {
		isAnimated() {
			return this.mcmeta && this.mcmeta.animation;
		},
		isIgnored() {
			return this.ignoreList.some((el) => this.src.includes(el));
		},
		notDoneString() {
			return this.$root.lang().gallery.error_message.texture_not_done;
		},
	},
	created() {
		// emit loaded immediately if not animating textures
		if (!this.playAnimations) this.$emit("loaded", false);
	},
};
</script>

<style lang="scss">
.theme--light .gallery-image-container {
	background: url(/resources/transparency-light.png) center / 100% no-repeat;
}
.theme--dark .gallery-image-container {
	background: url(/resources/transparency.png) center / 100% no-repeat;
}

.gallery-image-container {
	position: relative;
	background-size: cover;
	background-position: center;
	aspect-ratio: 1 !important;
}

.gallery-image {
	position: absolute;
	top: 0;
	left: 0;
	height: 100%;
	width: 100%;
	object-fit: contain;
	image-rendering: pixelated;
	cursor: pointer;
}

// effectively reduce opacity of checkered background by adding translucent overlay
.theme--light .not-done {
	background: rgba(255, 255, 255, 0.7);
}
.theme--dark .not-done {
	background: rgba(39, 39, 39, 0.7);
}

.not-done {
	word-break: break-word;
	overflow: hidden;

	// https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Containment/Container_queries#container_query_length_units
	container-type: inline-size;
}

// size text based on container so it looks good at any grid size/modal layout
.not-done-id {
	font-size: 25cqw;
}

.not-done-description {
	font-size: 10cqw;
}
</style>
