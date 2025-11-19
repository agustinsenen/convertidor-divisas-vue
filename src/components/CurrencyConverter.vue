<template>
    <div :class="['container py-4', darkMode ? 'bg-dark text-white' : 'bg-light text-dark']" style="min-height:100vh">

        <!-- Título y switch Tema - Doble tema oscuro - Para mas placer --> 
        <div class="d-flex justify-content-between align-items-center mb-4">
            <h2>🌎 Conversor de Divisas</h2>

            <div class="form-check form-switch">
                <input class="form-check-input" type="checkbox" v-model="darkMode" />
                <label class="form-check-label">Tema Oscuro</label>
            </div>
        </div>

        <!-- Selects -->
        <div class="card p-4 shadow" :class="darkMode ? 'bg-secondary text-white' : 'bg-white text-dark'">
            <div class="row mb-3">

                <!-- Divisa 1 -->
                <div class="col-md-6">
                    <label class="form-label fw-bold">Divisa 1</label>
                    <div class="input-group">
                        <span class="input-group-text">
                            <img :src="flags[fromCurrency]" width="24" />
                        </span>
                        <select class="form-select" v-model="fromCurrency">
                            <option v-for="(rate, currency) in rates" :key="currency" :value="currency">
                                {{ currency }}
                            </option>
                        </select>
                    </div>
                </div>

                <!-- Divisa 2 -->
                <div class="col-md-6">
                    <label class="form-label fw-bold">Divisa 2</label>
                    <div class="input-group">
                        <span class="input-group-text">
                            <img :src="flags[toCurrency]" width="24" />
                        </span>
                        <select class="form-select" v-model="toCurrency">
                            <option v-for="(rate, currency) in rates" :key="currency" :value="currency">
                                {{ currency }}
                            </option>
                        </select>
                    </div>
                </div>

            </div>

            <!-- Cantidad -->
            <div class="mb-3">
                <label class="form-label fw-bold">Cantidad</label>
                <input type="number" class="form-control" v-model.number="amount" min="0" />
            </div>

            <!-- Resultado -->
            <button class="btn btn-primary w-100 mb-3" @click="convertir">Convertir</button>

            <div v-if="resultado !== null" class="alert alert-info text-center fw-bold">
                {{ amount }} {{ fromCurrency }} = {{ resultado }} {{ toCurrency }}
            </div>
        </div>

        <!-- Historial -->
        <div class="card mt-4 p-3 shadow" :class="darkMode ? 'bg-secondary text-white' : 'bg-white text-dark'">
            <h4 class="mb-3">📜 Historial</h4>

            <ul class="list-group">
                <li v-for="(item, index) in historial" :key="index"
                    class="list-group-item d-flex justify-content-between align-items-center"
                    :class="darkMode ? 'bg-dark text-white' : ''">

                    <div>
                        {{ item.amount }} {{ item.from }} → {{ item.to }}
                    </div>
                    <span class="fw-bold">{{ item.result }}</span>
                </li>
            </ul>
        </div>

    </div>
</template>

<script setup>
    import { ref, onMounted } from "vue"

    const API_KEY = "018d8cc028b94ba3bda627e14762e424";
    const API_URL_BASE = `https://api.currencyfreaks.com/v2.0/rates/latest?apikey=${API_KEY}`;


    // Estados
    const rates = ref({})
    const amount = ref(1)
    const fromCurrency = ref("USD")
    const toCurrency = ref("EUR")
    const resultado = ref(null)
    const historial = ref([])
    const darkMode = ref(false)

    // Banderas (CDN) Por lo menos las basicas
    const flags = {
        USD: "https://flagcdn.com/us.svg",
        EUR: "https://flagcdn.com/eu.svg",
        ARS: "https://flagcdn.com/ar.svg",
        BRL: "https://flagcdn.com/br.svg",
        GBP: "https://flagcdn.com/gb.svg",
        JPY: "https://flagcdn.com/jp.svg",
        CAD: "https://flagcdn.com/ca.svg",
        AUD: "https://flagcdn.com/au.svg",
        CHF: "https://flagcdn.com/ch.svg",
    }

    // Cargar tasas
    const cargarTasas = async () => {
        try {
            const response = await fetch(API_URL_BASE)
            const data = await response.json()

            if (!data.rates) throw new Error("API inválida o key incorrecta")

            rates.value = data.rates

        } catch (error) {
            alert("Error al cargar tasas de CurrencyFreaks. Revisá la API Key.")
        }
    }

    // Convertir
    const convertir = () => {
        if (!rates.value[fromCurrency.value] || !rates.value[toCurrency.value]) return

        const fromRate = parseFloat(rates.value[fromCurrency.value])
        const toRate = parseFloat(rates.value[toCurrency.value])

        const result = ((toRate / fromRate) * amount.value).toFixed(2)
        resultado.value = result

        historial.value.unshift({
            amount: amount.value,
            from: fromCurrency.value,
            to: toCurrency.value,
            result,
        })
    }

    onMounted(cargarTasas)
</script>

<style>
    body.dark {
        background-color: #121212 !important;
    }
</style>
