<template>
  <div>
    <h1>学生名称:{{ name }}</h1>
    <h2>学生地址:{{ address }}</h2>
  </div>
</template>

<script type="text/javascript">

    export default  {
        // 组件名称 一般和文件名保持一致
        name : "Student",
        data() {
            return {
                name : "张三",
                address : "洛阳"
            }
        }
    }
</script>

<style lang="css">
    .demo {
        background-color: orange;
    }
</style>