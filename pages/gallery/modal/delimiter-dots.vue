<template>
	<div class="d-flex flex-row align-center justify-center my-3">
		<v-btn
			v-for="pack in packs"
			:key="pack"
			icon
			text
			:disabled="disabled"
			:width="size"
			:height="size"
			@click="$emit('click', pack)"
		>
			<v-icon
				:size="size"
				class="delimiter-dot"
				:class="{ selected: pack === scrolledPack && !disabled }"
			>
				mdi-circle-medium
			</v-icon>
		</v-btn>
	</div>
</template>

<script>
export default {
	name: "delimiter-dots",
	props: {
		value: {
			type: String,
			required: true,
		},
		packs: {
			type: Array,
			required: true,
		},
		disabled: {
			type: Boolean,
			required: false,
			default: false,
		},
		size: {
			type: String,
			required: true,
		},
	},
	emits: ["input", "click"],
	data() {
		return {
			scrolledPack: null,
		};
	},
	watch: {
		value: {
			handler(newValue) {
				this.scrolledPack = newValue;
			},
			immediate: true,
		},
		scrolledPack(newValue) {
			this.$emit("input", newValue);
		},
	},
};
</script>

<style lang="scss">
.theme--light .delimiter-dot {
	color: black !important;
}
.theme--dark .delimiter-dot {
	color: white !important;
}
// use opacity instead of color to make theming nicer
.delimiter-dot {
	opacity: 0.3;
	transition: all 0.25s ease;
}
.delimiter-dot:not(.selected):hover,
.delimiter-dot:not(.selected):focus {
	opacity: 0.7;
}
.delimiter-dot.selected {
	opacity: 1;
}
</style>
