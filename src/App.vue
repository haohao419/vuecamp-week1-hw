<script setup>
import { ref } from 'vue'
const menu = ref([
  {
    item: '珍珠奶茶',
    description: '香濃奶茶搭配QQ珍珠',
    price: 50,
    amount: 20,
  },
  {
    item: '冬瓜檸檬',
    description: '清新冬瓜配上新鮮檸檬',
    price: 45,
    amount: 18,
  },
  {
    item: '翡翠檸檬',
    description: '綠茶與檸檬的完美結合',
    price: 55,
    amount: 34,
  },
  {
    item: '四季春茶',
    description: '香醇四季春茶，回甘無比',
    price: 45,
    amount: 10,
  },
  {
    item: '阿薩姆奶茶',
    description: '阿薩姆紅茶搭配香醇鮮奶',
    price: 50,
    amount: 25,
  },
  {
    item: '檸檬冰茶',
    description: '檸檬與冰茶的清新組合',
    price: 45,
    amount: 20,
  },
  {
    item: '芒果綠茶',
    description: '芒果與綠茶的獨特風味',
    price: 55,
    amount: 18,
  },
  {
    item: '抹茶拿鐵',
    description: '抹茶與鮮奶的絕配',
    price: 60,
    amount: 20,
  },
])

const status = ref([false, false, false, false, false, false, false, false])

const temp = ref('')

const editStatus = (index) => {
  status.value[index] = true
}

const confirmEdit = (index) => {
  menu.value[index].item = temp.value
  temp.value = ''
  status.value[index] = false
}

const countAdd = (index) => {
  const target = menu.value[index]
  target.amount++
}
const countReduce = (index) => {
  const target = menu.value[index]
  target.amount--
  if (target.amount < 0) {
    target.amount = 0
    alert('數量不能小於0')
  }
}
</script>
<template>
  <h2>這是菜單表格</h2>
  <table>
    <thead>
      <tr>
        <th scope="col">品項</th>
        <th scope="col">描述</th>
        <th scope="col">價格</th>
        <th scope="col">庫存</th>
        <th scope="col">編輯</th>
        <th scope="col">修改</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="(i, index) in menu" :key="i.item">
        <td>{{ i.item }}</td>
        <td>
          <small>{{ i.description }}</small>
        </td>
        <td>{{ i.price }}</td>
        <td>
          <button type="button" @click="countReduce(index)">-</button>{{ i.amount
          }}<button type="button" @click="countAdd(index)">+</button>
        </td>
        <td>
          <button type="button" v-on:click="editStatus(index)">編輯品項</button>
        </td>
        <td class="editArea" v-if="status[index] === true">
          <input type="text" placeholder="編輯品項名稱" v-model="temp" />
          <button type="button" v-on:click="confirmEdit(index)">確認</button>
        </td>
      </tr>
    </tbody>
  </table>
</template>

<style scoped>
.editArea {
  display: inline-block;
}
</style>
