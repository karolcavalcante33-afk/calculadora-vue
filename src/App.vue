<script setup>
import { ref, computed } from 'vue'

const numero1 = ref(0)
const numero2 = ref(0)
const operacao = ref('+')

const resultado = computed(() => {
  const n1 = parseFloat(numero1.value)
  const n2 = parseFloat(numero2.value)

  switch (operacao.value) {
    case '+':
      return n1 + n2
    case '-':
      return n1 - n2
    case '*':
      return n1 * n2
    case '/':
      return n2 !== 0 ? n1 / n2 : 'Erro'
    default:
      return 0
  }
})
</script>

<template>
  <div class="container">
    <div class="card">
      <h1>Calculadora</h1>

      <input type="number" v-model="numero1" />
      <input type="number" v-model="numero2" />

      <select v-model="operacao">
        <option value="+">Soma (+)</option>
        <option value="-">Subtração (-)</option>
        <option value="*">Multiplicação (*)</option>
        <option value="/">Divisão (/)</option>
      </select>

      <div class="resultado">
        Resultado: {{ resultado }}
      </div>
    </div>
  </div>
</template>

<style scoped>
.container {
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #4e54c8, #8f94fb);
}

.card {
  background: #fff;
  padding: 30px;
  border-radius: 12px;
  width: 320px;
  text-align: center;
}

input, select {
  width: 100%;
  padding: 8px;
  margin: 8px 0;
}

.resultado {
  margin-top: 15px;
  font-weight: bold;
}
</style>
