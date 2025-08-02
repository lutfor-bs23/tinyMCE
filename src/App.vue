<script>
import Editor from '@tinymce/tinymce-vue'

export default {
  components: {
    Editor
  },
  data() {
    return {
      apiKey: import.meta.env.VITE_TINYMCE_KEY,
    }
  }
}
</script>


<template>
  <header>
    <img alt="Vue logo" class="logo" src="./assets/logo.svg" width="125" height="125" />
  </header>

  <main>
    <editor
      id="uuid"
      :api-key= apiKey
      :init="{
        plugins: 'advlist anchor autolink charmap code fullscreen help image insertdatetime link lists media preview searchreplace table visualblocks wordcount powerpaste advcode',
        toolbar: 'undo redo | styles | bold italic underline strikethrough | alignleft aligncenter alignright alignjustify | bullist numlist outdent indent | link image',
        height: 500,
        width: 800,
        powerpaste_word_import: function() {
          // use a native confirm dialog to prompt the user to choose between clean and merge
          return new Promise(function (resolve) {
            if (confirm('Would you like to keep formatting?')) {
              resolve('merge');
            } else {
              resolve('clean');
            }
          });
        },
        powerpaste_googledocs_imports: function() {
        // use a native confirm dialog to prompt the user to choose between clean and merge
        return new Promise(function (resolve) {
          if (confirm('Would you like to keep formatting?')) {
            resolve('merge');
          } else {
            resolve('clean');
          }
        });
      }
      }"
    />


  </main>
</template>

<style scoped>
header {
  line-height: 1.5;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }
}
</style>
