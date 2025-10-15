<template>
  <div class="card card-border bg-primary-content m-5">
    <div class="card-body">
      <img :src="produto.imagem" class="w-full h-48 object-cover" />
      <h2 class="card-title"><strong>{{ produto.nome }}</strong></h2>
      <p>{{ produto.descricao }}</p>
      <p>Valor à vista: <strong>R$ {{ produto.preco }}</strong> ({{ produto.desconto }}% de desconto!)</p>
      <p>Nota: <strong>{{ produto.nota }}</strong></p>
      <div class="card-actions justify-end">
        <button class="btn btn-primary">Comprar agora</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "Card",
  props: {
    produto: {
      type: Object,
      required: true
    }
  }
}
</script>