<template>
	<infinite-scroller
		class="gallery-grid ga-2 mx-auto"
		:style="{ gridTemplateColumns: `repeat(${shownColumns}, 1fr)` }"
		@more="showMore"
	>
		<!-- sort method in key ensures rerenders change the image (this took me an hour to figure out) -->
		<div
			v-for="texture in displayedTextures"
			:key="sort + texture.id"
			class="gallery-grid-image"
			@click.exact.stop="$emit('open', texture.id)"
			@click.exact.middle.stop="$emit('openNewTab', texture.id)"
			@click.exact.meta.stop="$emit('openNewTab', texture.id)"
		>
			<tippy-component placement="right-start" maxWidth="350px">
				<template #trigger>
					<gallery-image
						:src="texture.url"
						:alt="texture.name"
						:texture="texture"
						:mcmeta="texture.mcmeta"
						:ignored="checkIgnored(texture.url)"
						:playAnimations="playAnimations"
					/>
					<v-btn
						class="gallery-share"
						:class="{ 'ma-1': !useSmallShare }"
						:small="useSmallShare"
						absolute
						plain
						icon
						:title="$root.lang().gallery.share"
						@click.stop="$emit('share', texture.id)"
					>
						<v-icon :small="useSmallShare">mdi-share-variant</v-icon>
					</v-btn>
				</template>

				<gallery-tooltip
					:texture="texture"
					:mojang="isMojang"
					:contribution="texture.contribution"
					:ignored="checkIgnored(texture.url)"
					:idToUser="idToUser"
				/>
			</tippy-component>
		</div>
	</infinite-scroller>
</template>

<script>
import InfiniteScroller from "@layouts/infinite-scroller.vue";
import GalleryTooltip from "./gallery-tooltip.vue";
import GalleryImage from "./gallery-image.vue";
import { TippyComponent } from "vue-tippy";

// how many rows to add on scroll
const ROW_INCREMENT = 5;

export default {
	name: "gallery-grid",
	components: {
		InfiniteScroller,
		GalleryTooltip,
		GalleryImage,
		TippyComponent,
	},
	props: {
		textures: {
			type: Array,
			required: true,
		},
		pack: {
			type: String,
			required: true,
		},
		playAnimations: {
			type: Boolean,
			required: true,
		},
		sort: {
			type: String,
			required: true,
		},
		checkIgnored: {
			type: Function,
			required: true,
		},
		idToUser: {
			type: Object,
			required: true,
		},
		shownColumns: {
			type: Number,
			required: true,
		},
	},
	emits: ["open", "openNewTab", "share"],
	data() {
		return {
			displayedResults: 1,
		};
	},
	methods: {
		showMore() {
			this.displayedResults += this.pageLength;
		},
	},
	computed: {
		isMojang() {
			return ["default", "progart"].includes(this.pack);
		},
		sortedTextures() {
			return Array.from(this.textures).sort(this.sortMethods[this.sort]);
		},
		displayedTextures() {
			return this.sortedTextures.slice(0, this.displayedResults);
		},
		sortMethods() {
			// needs to be computed because we're using outer data for a closure
			const methods = {
				nameDesc: (a, b) => b.name.localeCompare(a.name),
				nameAsc: (a, b) => a.name.localeCompare(b.name),
				idDesc: (a, b) => Number(b.id) - Number(a.id),
				idAsc: (a, b) => Number(a.id) - Number(b.id),
				contribDesc: (a, b) => {
					if (this.isMojang) return methods.nameAsc(a, b);
					// later date wins (if the pack has no contributions put them at end)
					const aContrib = a.contribution?.date || 0;
					const bContrib = b.contribution?.date || 0;
					return bContrib - aContrib;
				},
			};
			return methods;
		},
		// how much to increment shown results by when scrolling
		pageLength() {
			return this.shownColumns * ROW_INCREMENT;
		},
		useSmallShare() {
			return this.shownColumns > 8;
		},
	},
	created() {
		// start off with more results than page increment for tall monitors
		this.displayedResults = this.pageLength * 3;
	},
};
</script>

<style lang="scss">
.gallery-grid {
	display: grid;
}

.gallery-grid-image {
	position: relative;
	// can open modal without texture being available
	cursor: pointer;
}

.gallery-share {
	top: 0;
	right: 0;
	opacity: 0;
	transition: all 0.25s ease;
}
.gallery-grid-image:hover .gallery-share {
	opacity: 1;
}
</style>
