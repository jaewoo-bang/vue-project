<template>
  <div>
    <h3>{{ msg }}</h3>
    <table>
      <thead>
        <tr>
          <th>상품명</th>
          <th>가격</th>
          <th>카테고리</th>
        </tr>
      </thead>
      <tbody>
        <tr v-bind:key="n" v-for="(prod, n) in prodList">
          <td>{{ prod.product_name }}</td>
          <td v-text="prod.price"></td>
          <td>{{ prod.category }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
export default {
  data() {
    return {
      msg: "학생목록",
      data: [
        { id: 1, name: "홍길동", age: 20 },
        { id: 2, name: "김민수", age: 22 },
        { id: 3, name: "고윤하", age: 22 },
      ],
      prodList: [],
    };
  },
  beforeCreate() {
    console.log("beforeCreate");
  },
  created() {
    console.log("created");
  },
  beforeMount() {
    console.log("beforeMount");
  },
  beforeUpdate() {
    console.log("beforeUpdate");
  },
  updated() {
    console.log("updated");
  },

  mounted() {
    // DataBindingList 컴포넌트가 생성이 되면 생성, 마운트, 소멸...
    fetch("http://192.168.0.8:3000/products")
      .then((response) => response.json())
      .then((result) => {
        console.log(result);
        this.prodList = result; // 데이터변경.
      });
  },
};
</script>

<style scoped></style>
