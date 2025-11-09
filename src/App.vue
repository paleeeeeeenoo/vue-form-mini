<template>
 <main>
 <h1>Формы во Vue 3 — простейший пример</h1>
 <form @submit.prevent="sendForm">
 <label>
 Имя:
 <input v-model.trim="name" placeholder="Введите имя" />
 </label>
 <p v-if="nameError" >{{ nameError }}</p>
 <label>
 Возраст:
 <input v-model.number="age" type="number" placeholder="Возраст" />
 </label>
 <p v-if="ageError">{{ ageError }}</p>
 <label>
 Страна:
 <select v-model="country">
 <option disabled value="">— выберите страну —</option>
 <option>Россия</option>
 <option>Казахстан</option>
 <option>Беларусь</option>
 </select>
 </label>
 <label>
 <input type="checkbox" v-model="accepted"/>
 Я принимаю условия
 </label>
 <button type="submit" :disabled="!formValid">
 Отправить
 </button>
 </form>
 <hr />
 <h3>Данные формы:</h3>
 <pre>{{ { name, age, country, accepted } }}</pre>
 </main>
</template>
<script setup>
import { ref, computed } from 'vue'
// создаём реактивные переменные
const name = ref('')
const age = ref(null)
const country = ref('')
const accepted = ref(false)
// базовая валидация
const nameError = computed(() => {
 if (name.value.trim().length === 0) return 'Введите имя'
 if (name.value.length < 2) return 'Слишком короткое имя'
 return ''
})
const ageError = computed(() => {
 if (age.value === null || age.value === '') return 'Введите возраст'
 if (isNaN(age.value)) return 'Возраст должен быть числом'
 if (age.value < 18) return 'Возраст должен быть ≥ 18'
 return ''
})
// форма валидна, если нет ошибок и чекбокс нажат
const formValid = computed(() =>
 !nameError.value && !ageError.value && accepted.value
)
// обработчик отправки
function sendForm() {
 if (!formValid.value) {
 alert('Исправьте ошибки перед отправкой!')
 return
 }
 alert(`Имя: ${name.value}\nВозраст: ${age.value}\nСтрана: ${country.value}`)
 console.log({
 name: name.value,
 age: age.value,
 country: country.value,
 accepted: accepted.value
 })
 // очистим форму
 name.value = ''
 age.value = null
 country.value = ''
 accepted.value = false
}
</script>
<style scoped>
input, select {
 display: block;
 margin: 5px 0 10px 0;
 padding: 6px 10px;
 border: 1px solid #ccc;
 border-radius: 6px;
 width: 100%;
}
button {
 padding: 8px 16px;
 border: none;
 border-radius: 6px;
 background-color: #2563eb;
 color: white;
 cursor: pointer;
}
button:disabled {
 opacity: 0.5;
 cursor: not-allowed;
}
</style>