<template>
	<div>
		<slot />
		<div ref="bottomElement" />
		<!-- chances are if you're using an infinite scroller you want an up button -->
		<v-btn
			v-if="showToTopBtn"
			fab
			class="to-top-btn"
			:title="$root.lang().global.btn.to_top"
			@click="toTop"
		>
			<v-icon large>mdi-chevron-up</v-icon>
		</v-btn>
	</div>
</template>

<script>
const SHOW_TOP_BTN_THRESHOLD = 500;
const SHOW_MORE_MARGIN = 300;

export default {
	name: "infinite-scroller",
	props: {
		hideUpButton: {
			type: Boolean,
			required: false,
			default: false,
		},
	},
	emits: ["more"],
	data() {
		return {
			scrollY: 0,
			// must maintain static references to listeners for unmounting
			scrollListener: () => {},
		};
	},
	methods: {
		isScrolledIntoView(el, margin = 0) {
			const rect = el.getBoundingClientRect();
			const elemTop = rect.top;
			const elemBottom = rect.bottom;
			return elemTop < window.innerHeight + margin && elemBottom >= 0;
		},
		toTop() {
			document.getElementById("main").scrollTo({ top: 0, behavior: "smooth" });
		},
	},
	computed: {
		showToTopBtn() {
			if (this.hideUpButton) return false;
			return this.scrollY > SHOW_TOP_BTN_THRESHOLD;
		},
	},
	mounted() {
		// initialize callback references (they need to be the same for unmounting)
		this.scrollListener = () => {
			const el = this.$refs.bottomElement;
			this.scrollY = document.getElementById("main").scrollTop;

			if (!el || !this.isScrolledIntoView(el, SHOW_MORE_MARGIN)) return;

			// add more results when near bottom
			this.$emit("more");
		};

		// add to main since it's the scrollable container
		document.getElementById("main")?.addEventListener("scroll", this.scrollListener);
		this.scrollListener();
	},
	destroyed() {
		document.getElementById("main")?.removeEventListener("scroll", this.scrollListener);
	},
};
</script>

<style lang="scss">
.to-top-btn {
	position: fixed;
	bottom: 64px;
	right: 64px;
	z-index: 202;
}
</style>
