通过form-generator生成的弹窗代码，其主要结构如下：  
这里注意三个地方的写法  
v-bind="$attrs"    // $attrs包含除prop传递的属性、class 和 style的父组件属性，v-bind绑定这些属性。可简单记为【属性穿透】  
v-on="$listeners"
``` 
<!-- child.vue -->
<template>
  <div>
    <el-dialog v-bind="$attrs" v-on="$listeners" @open="onOpen" @close="onClose">
      <el-row :gutter="15">
        <el-form ref="elForm" :model="formData" :rules="rules" size="medium" label-width="100px">
        </el-form>
      </el-row>
      <div slot="footer">
        <el-button @click="close">取消</el-button>
        <el-button type="primary" @click="handelConfirm">确定</el-button>
      </div>
    </el-dialog>
  </div>
</template>
<script>
export default {
  inheritAttrs: false,
  data() {
    return {
    }
  },
  methods: {
    onOpen() {},
    onClose() {
      this.$refs['elForm'].resetFields()
    },
    close() {
      this.$emit('update:visible', false)
    },
    handelConfirm() {
      this.$refs['elForm'].validate(valid => {
        if (!valid) return
        this.close()
      })
    },
  }
}
</script>
```
父组件中引用方式为
```
<child :visible.sync="visible" titile="某弹框"></child>
```