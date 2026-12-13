<template>
	<v-row justify="center" dense>
		<v-col
			v-for="{ key, label, color, count } in categories"
			:key="key"
			cols="12"
			:md="12 / (categories.length || 1)"
			sm="6"
		>
			<v-card
				class="py-2 px-4 d-flex align-center overflow-hidden main-container"
				:class="categoryClass(key)"
				style="height: 100%"
				:to="`/addons/review?status=${key}`"
			>
				<v-badge inline dot left :color="color" class="ml-n1">
					<div class="subtitle-1 mx-1">{{ label }}</div>
				</v-badge>
				<v-spacer />
				<span class="font-weight-bold">{{ count }}</span>
			</v-card>
		</v-col>
	</v-row>
</template>

<script>
export default {
	name: "review-categories",
	props: {
		status: {
			type: String,
			required: true,
		},
		categories: {
			// { key: string, label: string, color: string, count: string }[]
			type: Array,
			required: true,
		},
		activeColor: {
			type: String,
			required: true,
		},
	},
	methods: {
		categoryClass(category) {
			return category === this.status ? `${this.activeColor} selected` : "";
		},
	},
};
</script>
