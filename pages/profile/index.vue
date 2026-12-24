<template>
	<v-container class="form-container">
		<div class="d-flex flex-wrap align-center justify-space-between my-4 ga-4">
			<h1 class="text-h4">{{ $root.lang().profile.title }}</h1>
			<v-btn
				color="secondary"
				:href="`https://faithfulpack.net/user/${$root.user.id}`"
				:disabled="localUser.anonymous"
				target="_blank"
				rel="noopener noreferrer"
			>
				<v-icon left>mdi-open-in-new</v-icon>
				{{ $root.lang().profile.public_profile }}
			</v-btn>
		</div>
		<!-- easy to move each section into tabs/separate cards if needed -->
		<v-card class="main-container mb-2 pa-4">
			<h2 class="text-h5 mb-3">{{ $root.lang().profile.general.title }}</h2>
			<general-section v-model="localUser" :validate="validate" :users="users" />

			<h2 class="text-h5 mb-3 mt-6">{{ $root.lang().profile.social.title }}</h2>
			<social-section v-model="localUser" :validate="validate" />

			<h2 class="text-h5 mb-3 mt-6">{{ $root.lang().profile.account.title }}</h2>
			<account-section v-model="localUser" :validate="validate" :users="users" />

			<v-divider class="my-3" />

			<v-card-actions class="form-actions">
				<v-btn text color="error darken-1" :disabled="!isEdited" @click="reset">
					{{ $root.lang().global.btn.reset }}
				</v-btn>
				<v-btn
					text
					color="darken-1"
					:loading="sending"
					:disabled="!isEdited || !canSubmit"
					@click="send"
				>
					{{ $root.lang().global.btn.save }}
				</v-btn>
			</v-card-actions>
		</v-card>
	</v-container>
</template>

<script>
import axios from "axios";

import GeneralSection from "./general-section.vue";
import SocialSection from "./social-section.vue";
import AccountSection from "./account-section.vue";

export default {
	name: "profile-page",
	components: {
		GeneralSection,
		SocialSection,
		AccountSection,
	},
	data() {
		return {
			users: [],
			backupUser: {},
			localUser: {},
			validationObject: {},
			sending: false,
		};
	},
	methods: {
		validate(scope, value, msg) {
			const nonSocialScopes = ["username:", "bio:", "uuid:"];

			// socials are validated separately since there's multiple of them
			if (nonSocialScopes.some((tag) => scope.startsWith(tag)))
				this.$set(this.validationObject, scope, value);

			return value || msg.toString();
		},
		reset() {
			this.localUser = structuredClone(this.backupUser);
		},
		send() {
			this.sending = true;
			if (!this.$root.isLoggedIn) return;

			// clean data for validation, id/roles aren't sent
			const data = {
				username: this.localUser.username || "",
				bio: this.localUser.bio || "",
				uuid: this.localUser.uuid || "",
				media: this.cleanedMedia,
				anonymous: this.localUser.anonymous || false,
			};

			return this.$root
				.wrapSnackbar(
					axios.post(`${this.$root.apiURL}/users/profile`, data, this.$root.apiOptions),
				)
				.finally(() => {
					this.sending = false;
				});
		},
		async getUserInfo() {
			if (!this.$root.isLoggedIn) return;

			// use cached version to speed up loading (first things on page)
			this.localUser.username = this.$root.user.username;
			this.localUser.uuid = this.$root.user.uuid;
			this.localUser.anonymous = this.$root.user.anonymous;

			try {
				const user = (await axios.get(`${this.$root.apiURL}/users/profile`, this.$root.apiOptions))
					.data;

				// validation fix if new user or empty user
				user.username ||= "";
				user.uuid ||= "";
				user.bio ||= "";
				user.media ||= [];

				this.localUser = user;
				this.backupUser = structuredClone(user);
			} catch (err) {
				console.error(err);
				this.$root.showSnackbar(err, "error");
			}
		},
		update() {
			// prevents issues when deleting account
			this.$nextTick(() => this.getUserInfo());
		},
	},
	computed: {
		cleanedMedia() {
			return (this.localUser.media || [])
				.filter((m) => m.link && m.type)
				.map((m) => {
					delete m.key;
					return m;
				});
		},
		// not the most robust solution (relies on key order being the same) but it works
		isEdited() {
			return JSON.stringify(this.backupUser) !== JSON.stringify(this.localUser);
		},
		canSubmit() {
			// media handled separately since there's multiple
			const isMediaValid = (this.localUser.media || []).every(
				(m) => String.urlRegex.test(m.link) && settings.socials.includes(m.type),
			);
			return isMediaValid && Object.values(this.validationObject).every((v) => v === true);
		},
	},
	created() {
		axios
			.get(`${this.$root.apiURL}/users/names`, this.$root.apiOptions)
			.then((res) => {
				this.users = res.data;
			})
			.catch((err) => {
				console.error(err);
				this.$root.showSnackbar(err, "error");
			});

		this.$root.auth.addChangeListener(() => this.update());
		this.update();
	},
};
</script>
