<template>
  <div class="min-h-screen bg-gray-100">
    <Navbar />

    <div class="flex flex-wrap justify-center gap-8 p-10">
]      <div class="card bg-base-100 w-80 shadow-lg">
        <figure>
          <img
            style="margin-top: 10px; border-radius: 50%"
            src="https://ead.ifms.edu.br/pluginfile.php/1348696/user/icon/moove/f1?rev=27715122"
            alt="Arthur"
          />
        </figure>
        <div class="card-body">
          <h2 class="card-title">Arthur Pereira</h2>
          <p>
            Arthur é estudante do IFMS – Campus Ponta Porã, cursando o 6º semestre do Técnico em Informática.
            Desenvolveu este sistema inspirado no Mercado Livre como projeto de apresentação.
          </p>
        </div>
      </div>

      <div class="card bg-base-100 w-80 shadow-lg">
        <figure>
          <img
            style="margin-top: 10px; border-radius: 50%"
            src="https://ead.ifms.edu.br/pluginfile.php/1351984/user/icon/moove/f1?rev=39031582"
            alt="Julia"
          />
        </figure>
        <div class="card-body">
          <h2 class="card-title">Julia</h2>
          <p>
            Julia é estudante do IFMS – Campus Ponta Porã, cursando o 6º semestre do Técnico em Informática.
            Participou do desenvolvimento deste sistema inspirado no Mercado Livre.
          </p>
        </div>
      </div>
    </div>

    <Footer />
  </div>
</template>
<script>
  import Navbar from './Navbar.vue'
  import Footer from './Footer.vue'

  export default {
    name: "Apresentacao",
    components: {
      Navbar,
      Footer
    },
  }
</script>
