<script setup>
import { reactive } from "vue";
import Form from "./components/Form.vue";
import Header from "./components/Header.vue";

const estado = reactive({
	num1: 0,
	num2: 0,
	operador: "soma",
	result: 0,
});

function calcular() {
	const n1 = parseFloat(estado["num1"]);
	const n2 = parseFloat(estado["num2"]);

	switch (estado["operador"]) {
		case "soma":
			estado["result"] = n1 + n2;
			break;
		case "subtracao":
			estado["result"] = n1 - n2;
			break;
		case "multiplicacao":
			estado["result"] = n1 * n2;
			break;
		case "divisao":
			estado["result"] = n1 / n2;
			break;
		default:
			alert("Insira um valor válido");
	}
}
</script>

<template>
	<div class="container bg-secondary text-white rounded-3">
		<Header />
		<Form
			:num1="
				(e) => {
					estado['num1'] = e['target'].value;
					calcular();
				}
			"
			:num2="
				(e) => {
					estado['num2'] = e['target'].value;
					calcular();
				}
			"
			:result="estado['result']"
			:opcao="
				(e) => {
					estado['operador'] = e['target'].value;
					calcular();
				}
			"
			class="pb-5" />
	</div>
</template>
