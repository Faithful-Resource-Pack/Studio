<template>
	<v-container class="form-container">
		<h1 class="text-h4 py-4">{{ $root.lang().addons.titles.submit }}</h1>
		<addon-form
			addon-new
			:submitting="submitting"
			:screenshots="screenshotURLs"
			@submit="handleSubmit"
			@header="handleHeader"
			@screenshots="handleScreenshot"
		/>
	</v-container>
</template>

<script>
import axios from "axios";

import AddonForm from "./addon-form.vue";

export default {
	name: "new-addon-form",
	components: {
		AddonForm,
	},
	data() {
		return {
			header: undefined,
			/** @type {File[]} */
			screenshots: [],
			latestScreenId: 0,
			submitting: false,
		};
	},
	computed: {
		screenshotURLs() {
			return this.screenshots.map((file) => URL.createObjectURL(file));
		},
	},
	methods: {
		async handleSubmit(data) {
			if (!this.header)
				return this.$root.showSnackbar(
					this.$root.lang().addons.images.header.rules.image_required,
					"error",
				);

			this.submitting = true;
			try {
				// 1. Upload json information
				const response = await axios.post(
					`${this.$root.apiURL}/addons`,
					data,
					this.$root.apiOptions,
				);

				const addon = response.data;

				// 2. Upload header image
				const headerForm = new FormData();
				headerForm.set("file", this.header, this.header.name);
				await axios.post(
					`${this.$root.apiURL}/addons/${addon.id}/header`,
					headerForm,
					this.$root.apiOptions,
				);

				// 3. Upload add-on screenshots
				for (const screen of this.screenshots) {
					// don't ddos the api by uploading one by one
					// todo: look into uploading multiple images at once
					const form = new FormData();
					form.set("file", screen, screen.name);
					await axios.post(
						`${this.$root.apiURL}/addons/${addon.id}/screenshots`,
						form,
						this.$root.apiOptions,
					);
				}

				this.$root.showSnackbar(this.$root.lang().global.success_message, "success");
				this.$router.push("/addons/submissions");
			} catch (err) {
				console.error(err);
				this.$root.showSnackbar(err, "error");
			} finally {
				this.submitting = false;
			}
		},
		handleHeader(file, remove = false) {
			this.header = remove ? undefined : file;
		},
		handleScreenshot(screenshots, index, remove = false) {
			if (index < 0) return;
			if (remove) {
				this.screenshots.splice(index, 1);

				// force rerender as splice does only internal stuff
				this.$set(this, "screenshots", this.screenshots);
			} else {
				const files = Array.isArray(screenshots) ? screenshots : [screenshots];
				this.screenshots.push(...files);
			}
		},
	},
};
</script>
