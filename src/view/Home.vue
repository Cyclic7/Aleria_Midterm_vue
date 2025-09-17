

<template>
  <div class="container mt-3">
    <p class="mb-2">Post Search</p>
    <form @submit.prevent="fetchPost" class="mb-3">
      <div class="mb-3">
        <label for="id" class="form-label">Post ID:</label>
        <input id="id" type="number" v-model.number="id" min="1" required class="form-control" style="max-width: 200px;" />
      </div>
      <button type="submit" class="btn btn-primary">Search</button>
    </form>
    <div v-if="loading" class="alert alert-info">Loading...</div>

    <div v-if="error" class="alert alert-danger">{{ error }}</div>

    <div v-if="post" class="card">
      <div class="card-header">
        <h2 class="card-title">Post Details</h2>
      </div>
      <div class="card-body">
        <p><strong>Title:</strong> {{ post.title }}</p>
        <p><strong>Body:</strong> {{ post.body }}</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      id: null,
      post: null,
      loading: false,
      error: null
    };
  },
  methods: {
    async fetchPost() {
      this.loading = true;
      this.error = null;
      this.post = null;

      try {
        const response = await fetch(`https://jsonplaceholder.typicode.com/posts/${this.id}`);
        if (!response.ok) {
          throw new Error('Asa ang post?');
        }
        this.post = await response.json();
      } catch (err) {
        this.error = err.message;
      } finally {
        this.loading = false;
      }
    }
  }
};
</script>


