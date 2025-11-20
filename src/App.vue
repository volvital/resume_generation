<template>
  <div class="container column">
		<app-form @create-resume="createResume"></app-form>
		<app-view :blocks="blocks"></app-view>
  </div>
  <div class="container">
    <p>
      <button class="btn primary" @click="loadComments">Загрузить комментарии</button>
    </p>
		<app-comments-list :comments="comments" :loading="loading"></app-comments-list> 
  </div>
</template>

<script>
import axios from 'axios'
import AppCommentsList from './components/AppCommentsList.vue';
import AppView from './components/AppView.vue';
import AppForm from './components/AppForm.vue';
export default {
	data() {
		return {
			comments:[],
			loading: false,
			blocks:[]
		}
	},
	methods: {
		async loadComments() {
			try {
				this.loading = true
				const {data} = await axios.get('https://jsonplaceholder.typicode.com/comments?_limit=4')
				if (!data) {
					throw new Error('Коментариев пока нет')
				}
				this.comments = Object.keys(data).map(key => {
					return {
						id: key,
						...data[key]
					}
				})
				this.loading = false
			} catch (e) {
				this.loading = false
				console.log(e.message)
			}
		},
		createResume(type, value) {
			this.blocks.push({
				id: this.blocks.length + 1,
				type: type,
				value: value 
			})
		}
	},
	components: {
		AppCommentsList, 
		AppForm, 
		AppView
	}
}
</script>

<style>
  .avatar {
    display: flex;
    justify-content: center;
  }

  .avatar img {
    width: 150px;
    height: auto;
    border-radius: 50%;
  }
</style>
