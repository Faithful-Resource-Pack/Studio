<template>
	<div
		class="d-flex flex-row justify-center align-start"
		:class="{ 'flex-wrap': $vuetify.breakpoint.xs }"
	>
		<img class="mx-5" :src="avatar" :alt="$root.lang().profile.general.uuid.skin_alt_text" />
		<div class="flex-grow-1">
			<v-form lazy-validation>
				<v-text-field
					v-model="localUser.username"
					required
					:rules="usernameRules"
					:counter="usernameMaxLength"
					clearable
					:label="$root.lang().profile.general.username.label"
					:hint="$root.lang().profile.general.username.hint"
				/>
				<v-textarea
					v-model="localUser.bio"
					rows="3"
					no-resize
					:rules="bioRules"
					:counter="bioMaxLength"
					clearable
					:label="$root.lang().profile.general.bio.label"
					:placeholder="$root.lang().profile.general.bio.placeholder"
				/>
				<v-text-field
					v-model="localUser.uuid"
					placeholder="aaabbbcc-ddee-1122-3344-zzz555aadd33"
					:rules="uuidRules"
					:counter="uuidLength"
					clearable
					:label="$root.lang().profile.general.uuid.label"
					:hint="$root.lang().profile.general.uuid.hint"
				/>
			</v-form>
		</div>
	</div>
</template>

<script>
export default {
	name: "general-section",
	props: {
		value: {
			type: Object,
			required: true,
		},
		validate: {
			type: Function,
			required: true,
		},
		users: {
			type: Array,
			required: true,
		},
	},
	emits: ["input"],
	data() {
		return {
			localUser: {},
			usernameMinLength: 2,
			usernameMaxLength: 24,
			bioMaxLength: 160,
			uuidLength: 36,
			usernameRules: [
				(u) =>
					this.validate(
						"username:exists",
						u && typeof u === "string" && u.trim().length > this.usernameMinLength,
						this.$root
							.lang()
							.profile.general.username.rules.min.replace("%d", this.usernameMinLength),
					),
				(u) =>
					this.validate(
						"username:length",
						u && u.length <= this.usernameMaxLength,
						this.$root
							.lang()
							.profile.general.username.rules.max.replace("%d", this.usernameMaxLength),
					),
				(u) =>
					this.validate(
						"username:unique",
						u &&
							this.users.every(
								(user) =>
									// fix user not being able to set back to previous username
									user.id === this.$root.user.id ||
									user.username?.toLowerCase() !== u.toLowerCase(),
							),
						this.$root.lang().profile.general.username.rules.unique,
					),
			],
			bioRules: [
				(b) =>
					this.validate(
						"bio:length",
						(b && b.length <= this.bioMaxLength) || !b,
						this.$root.lang().profile.general.bio.rules.length.replace("%d", this.bioMaxLength),
					),
			],
			uuidRules: [
				(u) =>
					this.validate(
						"uuid:length",
						(u && u.length === this.uuidLength) || !u,
						this.$root.lang().profile.general.uuid.rules.length,
					),
			],
		};
	},
	computed: {
		avatar() {
			const base = this.$vuetify.breakpoint.xs
				? "https://vzge.me/head/128"
				: "https://vzge.me/full/256";

			const user =
				this.localUser.uuid && this.localUser.uuid.length === this.uuidLength
					? this.localUser.uuid
					: "X-Steve";
			return `${base}/${user}`;
		},
	},
	watch: {
		value(newValue) {
			this.localUser = newValue;
		},
		localUser(newValue) {
			this.$emit("input", newValue);
		},
	},
};
</script>
