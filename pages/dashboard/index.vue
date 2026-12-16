<template>
	<v-container class="dashboard-container">
		<h1 class="text-h4 py-4">{{ greeting }}</h1>

		<v-row class="dashboard-card-container">
			<v-col cols="12" md="3">
				<profile-card />
			</v-col>
			<v-col cols="12" md="9">
				<texture-card :colors="colors" />
			</v-col>
			<v-col cols="12" md="6">
				<addon-card />
			</v-col>
			<v-col cols="12" md="6">
				<contribution-stats-card :data="contributionStats" />
			</v-col>
			<v-col cols="12">
				<contribution-activity-card :colors="colors" :data="contributionStats" />
			</v-col>
		</v-row>
	</v-container>
</template>

<script>
import axios from "axios";

import AddonCard from "./addon-card.vue";
import ProfileCard from "./profile-card.vue";
import TextureCard from "./texture-card.vue";
import ContributionActivityCard from "./contribution-activity-card.vue";
import ContributionStatsCard from "./contribution-stats-card.vue";

export default {
	name: "dashboard-page",
	components: {
		AddonCard,
		ProfileCard,
		TextureCard,
		ContributionActivityCard,
		ContributionStatsCard,
	},
	data() {
		return {
			contributionStats: undefined,
		};
	},
	computed: {
		greeting() {
			return this.$root.user.username
				? this.$root.lang().dashboard.welcome_user.replace("%USER%", this.$root.user.username)
				: this.$root.lang().dashboard.welcome;
		},
		colors() {
			// https://colordesigner.io/gradient-generator
			return this.$root.theme.isDark
				? ["#1e1e1e", "#303c27", "#425d30", "#537f38", "#65a33f", "#76c945"]
				: ["#f0f0f0", "#b5dd9e", "#a6d889", "#97d374", "#87ce5d", "#76c945"];
		},
	},
	created() {
		axios.get(`${this.$root.apiURL}/contributions/stats`, this.$root.apiOptions).then((res) => {
			this.contributionStats = res.data;
		});
	},
};
</script>

<style lang="scss">
@media screen and (max-width: 1904px) {
	// no padding on midsize screens and down
	.dashboard-container {
		max-width: 100% !important;
		// match padding from vuetify grid gap (no margins otherwise)
		padding: 16px 24px;
	}
}
@media screen and (max-width: 600px) {
	// match padding of regular v-container
	.dashboard-container {
		padding: 12px;
	}
}

.dashboard-card-container > * {
	display: flex;
	align-items: stretch;
}

.dashboard-stat {
	background-color: rgba(0, 0, 0, 0.05);
	width: 100%;
}

.theme--dark .dashboard-stat {
	background: rgba(0, 0, 0, 0.2);
}

// custom skeleton loader tooltip styles
.loader > * {
	width: 100%;
	min-height: 17px;
	margin-bottom: 0;
}

.loader .v-skeleton-loader__heading {
	border-radius: 8px;
}

.paragraph-loader {
	min-height: 48px;
}
</style>
