<template>
	<div class="loader" v-if="loading"></div>
    <div class="card" v-else>
			<h2>Комментарии</h2>
			<div v-if="comments.length !== 0">
				<ul class="list">
					<li class="list-item" v-for="comment in comments" :key="comment.id">
						<div>
							<p><strong>{{ comment.email }}</strong></p>
							<small>{{ comment.body }}</small>
						</div>
					</li>
				</ul>
			</div>
			<div v-else>
				<h4>Комментариев пока нет. Загрузите коментарии</h4>
			</div>
		</div>
	
</template>
<script>
export default {
  props: ['comments', 'loading']
}
</script>
<style>
	
</style>