<script setup lang="ts">
</script>

<template>
  <main class="page">
    <section class="card-topo">
      <div class="card-titulo-grande">
        <h1>Bem-vindo ao meu treino de CSS puro</h1>
      </div>

      <div class="card-content-default">
        <p>
          A principal ideia desse repositório é:
        </p>

        <ul>
          <li>Reduzir minha dependência sobre frameworks CSS</li>
          <li>Aprofundar em conceitos que estes mesmos frameworks utilizam</li>
          <li>Treinar não só CSS, mas layout web em geral</li>
        </ul>

        <p>
          Para isso, vou gerar diversos layouts diferentes, com distintas temáticas e caminhos artísticos, iterando aos poucos.
          Ao final, espero montar um repositório que sirva tanto como referência do meu trabalho quanto como cola para outros projetos.
        </p>
      </div>
    </section>
  </main>
</template>

<style lang="css">
* {
  box-sizing: border-box;
}

main.page {
  font-family: sans-serif;
  padding: 25px 16px;
}

main .card-topo {
  width: min(100%, 900px);
  margin-inline: auto;
  border: 2px solid #14144c;
  border-radius: 64px;
  padding: 30px 24px 16px;
  background-color: #f1eaea;
  display: flex;
  flex-direction: column;
}

main .card-titulo-grande {
  width: fit-content;
  margin-inline: auto;
  border-bottom: 2px solid #14144c;
  padding-bottom: 6px;
}

main .card-titulo-grande h1 {
  margin: 0;
  font-size: 1.4rem;
  text-align: center;
}

main .card-content-default {
  padding: 16px 8px 8px;
  line-height: 1.6;
}

main .card-content-default p {
  margin: 0 0 12px;
}

main .card-content-default ul {
  margin: 0 0 12px 20px;
  padding: 0;
}

main .card-content-default li {
  margin-bottom: 8px;
}
</style>