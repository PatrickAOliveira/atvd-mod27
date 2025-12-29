<script setup>
import { ref } from "vue";

const operador = ref("soma");
const props = defineProps(["num1", "num2", "opcao", "result"]);
</script>

<template>
	<form>
		<div class="row justify-content-center mb-5">
			<div class="col-md-5">
				<select
					class="form-control"
					v-model="operador"
					@change="props['opcao']">
					<option value="soma">Soma</option>
					<option value="subtracao">Subtração</option>
					<option value="multiplicacao">Multiplicação</option>
					<option value="divisao">Divisão</option>
				</select>
			</div>
		</div>
		<div class="row justify-content-center">
			<div class="col-md">
				<input
					type="number"
					class="form-control"
					@keyup="props['num1']"
					placeholder="Digite o primeiro número"
					required />
			</div>
			<div class="col-md-1 icon-operator">
				<i
					v-if="operador === 'soma'"
					class="bi bi-plus"
					style="color: black; font-size: 26px"></i>
				<i
					v-else-if="operador === 'subtracao'"
					class="bi bi-dash"
					style="color: black; font-size: 26px"></i>
				<i
					v-else-if="operador === 'multiplicacao'"
					class="bi bi-x"
					style="color: black; font-size: 26px"></i>
				<i
					v-else-if="operador === 'divisao'"
					class="bi bi-slash"
					style="color: black; font-size: 26px"></i>
			</div>
			<div class="col-md">
				<input
					type="number"
					class="form-control"
					@keyup="props['num2']"
					placeholder="Digite o segundo número"
					required />
			</div>
			<div class="col-md-1 img-equal">
				<img src="../images/equal.png" alt="Equal" />
			</div>
			<div class="col-md">
				<input
					type="number"
					class="form-control"
					:value="props['result']"
					readonly />
			</div>
		</div>
	</form>
</template>

<style scoped>
img {
	width: 20px;
	height: 20px;
	margin: 0 12px;
}

@media (max-width: 764px) {
	.img-equal {
		display: flex;
		justify-content: center;
		align-items: center;
		padding: 10px;
	}
	.icon-operator {
		display: flex;
		justify-content: center;
		align-items: center;
	}
}
</style>
