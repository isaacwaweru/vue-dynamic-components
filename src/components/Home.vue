<template>
  <h1>Home page</h1>
</template>

<script>
export default {
  name: "Home",
  data() {
    return {
      msg: "Hello world!",
    };
  },
  mounted() {
    console.log("Home mounted!");
  },
  unmounted() {
    console.log("Home umounted!!");
  },
  activated() {
    console.log("Home activated!");
  },
  deactivated() {
    console.log("Home deactivated!");
  },
};
</script>
