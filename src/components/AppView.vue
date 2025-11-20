<template>
	<div class="card card-w70">
			<h3 v-if="blocks.length === 0">Добавьте первый блок, чтобы увидеть результат</h3>
			<template v-else>
				<component		
					v-for="block in blocks"
					:key="block.id"
					:is="'app-view-' + block.type"
					v-bind="{value: block.value}"
				></component>
			</template>
    </div>
</template>
<script>
import AppViewTitle from './AppViewTitle.vue';
import AppViewAvatar from './AppViewAvatar.vue';
import AppViewSubtitle from './AppViewSubtitle.vue';
import AppViewText from './AppViewText.vue';

export default {
	props:['blocks'],
	components: {AppViewAvatar, AppViewSubtitle, AppViewText, AppViewTitle}
}
</script>
<style>
	
</style>