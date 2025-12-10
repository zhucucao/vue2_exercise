<template>
  <div class="demo">
    <h1>学校名称:{{ name }}</h1>
    <h2>学校地址:{{ address }}</h2>
    <button @click="showName">点我提示学校名</button>
  </div>
</template>

<script type="text/javascript">
    // const school =  Vue.extend({
    //     data() {
    //         return {
    //             name : "尚硅谷",
    //             address : "北京昌平"
    //         }
    //     },
    //     methods : {
    //         schoolName() {
    //             alert(this.schoolName)
    //         }
    //     }
    // })
    // 默认暴露。import {xxx} from xx
    // export default school 

    export default  {
        // 组件名称 一般和文件名保持一致
        name : "School",
        data() {
            return {
                name : "尚硅谷",
                address : "北京昌平"
            }
        },
        methods : {
            schoolName() {
                alert(this.schoolName)
            }
        }
    }
</script>

<style lang="css">
    .demo {
        background-color: orange;
    }
</style>