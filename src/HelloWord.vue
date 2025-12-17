<template>
    <div>
      {{ name }}
    </div>
  </template>
  
  <script>
  export default {
    props: {
      name: {
        type: String,
        required: true,
        default: "Lola"
      }
    }
  }
  </script>
  
  <style>
  </style>
  