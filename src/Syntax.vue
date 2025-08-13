<script setup>
 const message = "Hello World!"
 const rawHtml = '<div><h1>Title</h1><span style="color: red">This should be red.</span></div>'
 const buttonId = "button-id" 
 const isButtonDisabled = false
 const objectOfAttrs = {
  id: 'container',
  class: 'wrapper',
  style: {
    color: 'blue'
  }
 }
 const number = 2
 const listString = 'a,s,d,f,g,h'
 const convertID = (data) => data.split(',').reverse().join('-')
 const attributeName = 'href'
 const url = "http://kungfutech.edu.vn"
</script>

<template>
  <h1>Basic Syntax</h1>
  <p>Message: {{message}}</p>
  
  <p>Using text interpolation: {{ rawHtml }}</p>
  <p>Using v-html directive: <span v-html="rawHtml"></span></p>
  <button :id="convertID(listString)" :disabled=isButtonDisabled>{{isButtonDisabled ? 'disabled' : 'Click Here!'}}</button>
  <button v-bind="objectOfAttrs">Click On!</button>
  <button>Number: {{ number * 2}}</button>
  <a v-bind:[attributeName]="url">click here!</a>
</template>

<style scoped></style>