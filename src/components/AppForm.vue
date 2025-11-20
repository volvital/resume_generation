<template>
	<form class="card card-w30" @submit.prevent="submit">
		<div class="form-control">
			<label for="type">Тип блока</label>
			<select id="type" v-model="type">
				<option value="title">Заголовок</option>
				<option value="subtitle">Подзаголовок</option>
				<option value="avatar">Аватар</option>
				<option value="text">Текст</option>
			</select>
		</div>
		<div class="form-control">
			<label for="value">Значение</label>
			<textarea id="value" rows="3" v-model.trim="value"></textarea>
		</div>
		<button class="btn primary" :disabled="value.length < 4">Добавить</button>
	</form>
</template>
<script>
export default {
	data() {
		return {
			type: 'title',
			value: '',
		}
	},
	emits:['create-resume'],
	methods: {
		submit() {
			this.$emit('create-resume', this.type, this.value)
			this.type = 'title'
			this.value = ''
		}
	}
}
</script>
<style>
	
</style>