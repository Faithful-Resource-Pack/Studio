<template>
	<v-expansion-panels accordion flat :multiple="$vuetify.breakpoint.smAndUp">
		<v-expansion-panel
			v-for="{ pack, contribs } in contributionsByPack"
			:key="pack.id"
			:disabled="!contribs.length"
		>
			<v-expansion-panel-header expand-icon="mdi-menu-down" class="pa-0">
				<!-- need to visually disable list too (doesn't inherit behavior) -->
				<v-list-item class="px-0" :disabled="!contribs.length">
					<v-list-item-avatar class="database-list-avatar">
						<v-img :src="pack.logo" />
					</v-list-item-avatar>
					<v-list-item-content>
						<v-list-item-title>{{ pack.name }}</v-list-item-title>
						<v-list-item-subtitle>
							{{ contributionsString(contribs.length) }}
						</v-list-item-subtitle>
					</v-list-item-content>
				</v-list-item>
			</v-expansion-panel-header>
			<v-expansion-panel-content>
				<v-list-item
					v-for="contribution in contribs"
					:key="contribution.id"
					class="ps-4 pe-0"
					dense
					:style="{ borderLeft: `1px solid #${$root.theme.isDark ? 'ffffff' : '000000'}33` }"
				>
					<v-list-item-content>
						<v-list-item-title>
							{{ $root.formatDate(contribution.date) }}
							<v-btn
								x-small
								icon
								class="text--secondary"
								@click="copySubmissionAuthors(contribution.authors)"
							>
								<v-icon x-small>mdi-content-copy</v-icon>
							</v-btn>
						</v-list-item-title>
						<v-list-item-subtitle>
							<div class="d-flex flex-row flex-wrap ga-2">
								<v-chip
									v-for="author in contribution.authors"
									:key="author.id"
									small
									:href="`https://faithfulpack.net/user/${author.id}`"
									target="_blank"
									rel="noopener noreferrer"
								>
									<v-img
										width="16"
										height="16"
										:src="`https://vzge.me/face/16/${author.uuid || 'X-Steve'}`"
										class="mr-1"
										:alt="
											$root
												.lang()
												.global.account_manager.avatar_alt_text.replace('%s', author.username)
										"
									/>
									{{ author.username }}
								</v-chip>
							</div>
						</v-list-item-subtitle>
					</v-list-item-content>
				</v-list-item>
			</v-expansion-panel-content>
		</v-expansion-panel>
	</v-expansion-panels>
</template>

<script>
const PACK_ORDER = [
	"faithful_32x",
	"faithful_64x",
	"classic_faithful_32x",
	"classic_faithful_64x",
	"classic_faithful_32x_jappa",
	"classic_faithful_64x_jappa",
];

export default {
	name: "author-tab",
	props: {
		contributions: {
			type: Array,
			required: true,
		},
		packToName: {
			type: Object,
			required: true,
		},
		idToUser: {
			type: Object,
			required: true,
		},
	},
	methods: {
		copySubmissionAuthors(authors) {
			const authorString = authors
				.map((a) => {
					// there is almost certainly a better way to check if the user is anonymous
					if (a.username === this.$root.lang().gallery.error_message.user_anonymous)
						return `<@${a.id}>`;
					return `{${a.username}}`;
				})
				.join(" ");

			navigator.clipboard.writeText(authorString);
			this.$root.showSnackbar(this.$root.lang().gallery.authors_copied_to_clipboard, "success");
		},
		filterContributions(pack) {
			return this.contributions
				.filter((el) => pack === el.pack)
				.sort((a, b) => b.date - a.date)
				.map((el) => ({
					id: el.id,
					date: this.$root.formatDate(el.date),
					authors: el.authors.map((id) => {
						const user = this.idToUser[id];
						if (user && user.username) return user;
						return {
							id,
							username: this.$root.lang().gallery.error_message.user_anonymous,
							uuid: "X-Steve",
						};
					}),
				}));
		},
		contributionsString(length) {
			const baseStrings = this.$root.lang().database.contributions;
			const base =
				length === 1
					? baseStrings.contribution_count_singular
					: baseStrings.contribution_count_plural;
			return base.replace("%d", length);
		},
	},
	computed: {
		contributionsByPack() {
			if (!Object.keys(this.packToName).length) return [];
			return PACK_ORDER.map((pack) => ({
				pack: this.packToName[pack],
				contribs: this.filterContributions(pack),
			}));
		},
	},
};
</script>
