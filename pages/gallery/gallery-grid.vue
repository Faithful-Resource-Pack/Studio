<template>
	<infinite-scroller
		class="gallery-grid ga-2 mx-auto"
		:style="{ gridTemplateColumns: `repeat(${shownColumns}, 1fr)` }"
		@more="showMore"
	>
		<!-- sort method in key ensures rerenders change the image (this took me an hour to figure out) -->
		<div
			v-for="texture in displayedTextures"
			:key="sort + texture.textureID"
			class="gallery-grid-image"
			@click.exact.stop="$emit('open', texture.textureID)"
			@click.exact.middle.stop="$emit('openNewTab', texture.textureID)"
			@click.exact.meta.stop="$emit('openNewTab', texture.textureID)"
		>
			<tippy-component :to="texture.id" placement="right-start" maxWidth="350px">
				<template #trigger>
					<!-- hack for grid using texture.textureID but modal using texture.id -->
					<gallery-image
						:src="texture.url"
						:alt="texture.name"
						:texture="{ id: texture.textureID, name: texture.name }"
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
						@click.stop="$emit('share', texture.textureID)"
					>
						<v-icon :small="useSmallShare">mdi-share-variant</v-icon>
					</v-btn>
				</template>

				<gallery-tooltip
					:texture="texture"
					:mojang="isMojang"
					:contribution="lastContributions?.[texture.textureID]"
					:ignored="checkIgnored(texture.url)"
					:idToUser="idToUser"
				/>
			</tippy-component>
		</div>
	</infinite-scroller>
</template>

<script>
import axios from "axios";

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
			width: 0,
			loadedContributions: {},
			// number of displayed results
			displayedResults: 1,
			// must maintain static references to listeners for unmounting
			resizeListener: () => {},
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
				idDesc: (a, b) => Number(b.textureID) - Number(a.textureID),
				idAsc: (a, b) => Number(a.textureID) - Number(b.textureID),
				contribDesc: (a, b) => {
					if (!this.lastContributions) return methods.nameAsc(a, b);
					// later date wins (if the pack has no contributions put them at end)
					const aContrib = this.lastContributions[a.textureID]?.date || 0;
					const bContrib = this.lastContributions[b.textureID]?.date || 0;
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
		lastContributions() {
			if (this.isMojang) return undefined;
			return this.loadedContributions[this.pack];
		},
	},
	created() {
		// cache once for all packs
		axios.get(`${this.$root.apiURL}/contributions/current`).then((res) => {
			this.loadedContributions = res.data.reduce((acc, cur) => {
				acc[cur.pack] ||= [];
				acc[cur.pack][cur.texture] = cur;
				return acc;
			}, {});
		});

		// start off with more results than page increment for tall monitors
		this.displayedResults = this.pageLength * 3;
	},
	mounted() {
		// initialize callback references (they need to be the same for unmounting)
		this.resizeListener = () => {
			this.width = this.$el.clientWidth;
		};

		window.addEventListener("resize", this.resizeListener);
		this.resizeListener();
	},
	destroyed() {
		window.removeEventListener("resize", this.resizeListener);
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
