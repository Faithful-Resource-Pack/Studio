<template>
	<v-row justify="center" dense>
		<v-col
			v-for="{ key, label, color, icon, count } in categories"
			:key="key"
			cols="12"
			:md="12 / (categories.length || 1)"
			sm="6"
		>
			<v-card
				class="py-2 px-4 d-flex align-center overflow-hidden main-container"
				:class="{ [`${activeColor} selected`]: key === status }"
				style="height: 100%"
				:to="`/addons/review?status=${key}`"
			>
				<v-icon :color="color" small left>{{ icon }}</v-icon>
				{{ label }}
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
			// { key: string, label: string, color: string, icon: string, count: string }[]
			type: Array,
			required: true,
		},
		activeColor: {
			type: String,
			required: true,
		},
	},
};
</script>
