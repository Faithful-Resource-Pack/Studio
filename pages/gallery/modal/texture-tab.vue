<template>
	<v-expansion-panels accordion :multiple="$vuetify.breakpoint.smAndUp" flat :value="init">
		<v-expansion-panel v-for="use in uses" :key="use.id">
			<v-expansion-panel-header expand-icon="mdi-menu-down" class="pa-0">
				<v-list-item class="px-0">
					<v-list-item-avatar rounded class="secondary white--text use-id">
						#{{ use.id }}
					</v-list-item-avatar>
					<v-list-item-content>
						<v-list-item-title>
							<template v-if="use.name">{{ use.name }}</template>
							<template v-else>
								<i>{{ $root.lang().database.nameless }}</i>
							</template>
						</v-list-item-title>
						<v-list-item-subtitle>{{ use.edition.toTitleCase() }} Edition</v-list-item-subtitle>
					</v-list-item-content>
				</v-list-item>
			</v-expansion-panel-header>
			<v-expansion-panel-content>
				<v-list-item
					v-for="path in paths[use.id]"
					:key="path.id"
					class="ps-4 pe-0"
					dense
					:style="{ borderLeft: `1px solid #${$root.theme.isDark ? 'ffffff' : '000000'}33` }"
				>
					<v-list-item-content>
						<v-list-item-title>{{ path.name }}</v-list-item-title>
						<v-list-item-subtitle>{{ formatPathVersions(path.versions) }}</v-list-item-subtitle>
					</v-list-item-content>
				</v-list-item>
			</v-expansion-panel-content>
		</v-expansion-panel>
	</v-expansion-panels>
</template>

<script>
import versionSorter from "@helpers/versionSorter";

export default {
	name: "texture-tab",
	props: {
		textureObj: {
			type: Object,
			required: true,
		},
	},
	methods: {
		formatPathVersions(versions) {
			if (versions.length === 1) return versions[0];
			// use nbsp to prevent weirdness on mobile
			return `${versions[0]} – ${versions[versions.length - 1]}`;
		},
	},
	computed: {
		uses() {
			return this.textureObj.uses;
		},
		paths() {
			return Object.groupBy(
				this.textureObj.paths.map((path) => ({
					...path,
					// sort() mutates the original array so we need to clone it
					versions: Array.from(path.versions).sort(versionSorter),
				})),
				({ use }) => use,
			);
		},
		init() {
			return this.$vuetify.breakpoint.smAndUp
				? Array.from({ length: this.uses.length }, (_, i) => i)
				: null;
		},
	},
};
</script>
