<template>
	<div class="gallery-info py-3">
		<prism-editor
			v-model="jsonData"
			class="json-editor"
			:highlight="highlighter"
			line-numbers
			readonly
		/>
	</div>
</template>

<script>
import Prism from "prismjs";
import { PrismEditor } from "vue-prism-editor";

export default {
	name: "animation-tab",
	components: {
		PrismEditor,
	},
	props: {
		mcmeta: {
			type: Object,
			required: true,
		},
	},
	computed: {
		jsonData() {
			return JSON.stringify(this.mcmeta, null, 2);
		},
	},
	methods: {
		highlighter(code) {
			return Prism.highlight(code, Prism.languages.js, "json");
		},
	},
};
</script>
