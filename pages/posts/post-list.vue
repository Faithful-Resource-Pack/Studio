<template>
	<v-container class="flex-grow-1">
		<h1 class="text-h4 py-4">
			{{ $root.lang().posts.titles.list }}
			<v-progress-circular v-if="loading" indeterminate class="ml-2" />
		</h1>

		<ascii-error
			v-if="!loading && !posts.length"
			:subtitle="error || $root.lang().global.no_results"
			:errorCode="errorCode"
		/>
		<template v-else>
			<h2 class="text-h5 my-2">{{ $root.lang().posts.list.type_filter }}</h2>
			<div class="selector">
				<v-btn
					v-for="postType in availableTypes"
					:key="postType"
					:class="['my-1 mr-2', { 'v-btn--active primary': postType === type }]"
					@click="selectType(postType)"
				>
					{{ postType }}
				</v-btn>
			</div>

			<h2 class="text-h5 my-2">{{ $root.lang().database.search }}</h2>
			<search-box v-model="search" class="my-2" :placeholder="$root.lang().posts.list.search" />

			<v-btn block class="my-6" color="secondary" to="/posts/new">
				<v-icon left>mdi-plus</v-icon>
				{{ $root.lang().posts.titles.new }}
			</v-btn>

			<h2 class="text-h5 my-2">
				{{ $root.lang().posts.list.post_results }}
				<template v-if="!loading">({{ shownPosts.length }})</template>
			</h2>

			<card-grid v-if="loading || shownPosts.length" :items="shownPosts" :loading="loading">
				<template #default="post">
					<!-- handles loading/error states automatically -->
					<emitting-image
						:src="
							post.header_img ||
							'https://database.faithfulpack.net/images/website/posts/placeholder.jpg'
						"
						:aspect-ratio="16 / 9"
						:alt="$root.lang().posts.general.header_img.label"
					/>
					<v-card-title class="d-block" style="word-break: break-word">
						{{ postTitle(post.title).title }}
						<v-btn
							v-if="post.published"
							right
							color="blue"
							:href="`https://faithfulpack.net${post.permalink}`"
							target="_blank"
							rel="noopener noreferrer"
							:title="$root.lang().posts.list.go_to_post"
							icon
							small
						>
							<v-icon small>mdi-open-in-new</v-icon>
						</v-btn>
					</v-card-title>
					<v-card-subtitle>{{ postTitle(post.title).subtitle }}</v-card-subtitle>
					<v-card-text class="d-flex align-start flex-grow-1">
						<v-icon small :color="post.published ? 'green' : 'yellow'">
							{{ post.published ? "mdi-check-circle" : "mdi-clock" }}
						</v-icon>
						<!-- by default it grows to the full container -->
						<v-list-item dense style="flex: unset; min-height: 0" class="px-2">
							<v-list-item-content class="py-0">
								<v-list-item-title>{{ postDate(post) }}</v-list-item-title>
								<v-list-item-subtitle>{{ post.permalink }}</v-list-item-subtitle>
							</v-list-item-content>
						</v-list-item>
					</v-card-text>
					<v-card-actions class="justify-end">
						<v-btn text :to="`/posts/edit/${post.id}`">
							{{ $root.lang().global.btn.edit }}
						</v-btn>
						<v-btn color="red" text @click="deletePost(post)">
							{{ $root.lang().global.btn.delete }}
						</v-btn>
					</v-card-actions>
				</template>
			</card-grid>
			<v-card v-else class="main-container pa-2 text-center">
				<div class="text-h6 my-2">
					<v-icon left>mdi-alert-circle-outline</v-icon>
					{{ error || $root.lang().global.no_results }}
				</div>
			</v-card>
		</template>

		<post-remove-confirm
			v-model="removeOpen"
			:post="removeData"
			@close="(success) => success && getPosts()"
		/>
	</v-container>
</template>

<script>
import axios from "axios";

import CardGrid from "@layouts/card-grid.vue";
import SearchBox from "@components/search-box.vue";
import AsciiError from "@components/ascii-error.vue";
import EmittingImage from "@components/emitting-image.vue";
import PostRemoveConfirm from "./post-remove-confirm.vue";

export default {
	name: "post-list",
	components: {
		AsciiError,
		CardGrid,
		SearchBox,
		EmittingImage,
		PostRemoveConfirm,
	},
	data() {
		return {
			removeOpen: false,
			removeData: {},
			posts: [],
			type: "all",
			search: null,
			loading: true,
			errorCode: undefined,
			error: undefined,
			failed: {},
		};
	},
	methods: {
		getPosts() {
			axios
				.get(`${this.$root.apiURL}/posts/raw`, this.$root.apiOptions)
				.then((res) => {
					this.posts = Object.values(res.data).sort((a, b) => new Date(b.date) - new Date(a.date));
				})
				.catch((err) => {
					console.error(err);
					this.errorCode = err.response?.status;
					this.error =
						err.response.data?.message ||
						err.response.statusText ||
						this.$root.lang().global.no_results;
				})
				.finally(() => {
					this.loading = false;
				});
		},
		postTitle(baseTitle) {
			const splitTitle = baseTitle.split(": ");
			const title = splitTitle.length === 1 ? baseTitle : splitTitle.slice(1).join(": ");
			const subtitle = splitTitle.length === 1 ? "" : splitTitle[0];
			return { title, subtitle };
		},
		postDate(post) {
			const string = this.$root.lang().posts.status[post.published ? "published" : "draft"];
			return string.replace("%s", this.$root.formatDate(post.date));
		},
		deletePost(post) {
			this.removeOpen = true;
			this.removeData = post;
		},
		selectType(type) {
			this.type = type;
		},
	},
	computed: {
		availableTypes() {
			return ["all", ...Object.keys(this.postsByType).sort()];
		},
		postsByType() {
			return Object.groupBy(this.posts, ({ title }) => this.postTitle(title)?.subtitle || "none");
		},
		shownPosts() {
			const basePosts = this.type === "all" ? this.posts : this.postsByType[this.type];
			return this.search
				? basePosts.filter((a) => a.title.toLowerCase().includes(this.search.toLowerCase()))
				: basePosts;
		},
	},
	created() {
		this.getPosts();
	},
};
</script>
