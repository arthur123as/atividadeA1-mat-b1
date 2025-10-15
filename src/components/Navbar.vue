<template>
  <div class="navbar shadow-sm bg-primary-content" style="background: #ffe600;">
    <div class="flex flex-1 items-center gap-4">
      <a
        href="https://www.mercadolivre.com.br"
        target="_blank"
        rel="noopener noreferrer"
      >
        <img
          src="https://upload.wikimedia.org/wikipedia/pt/0/04/Logotipo_MercadoLivre.png"
          alt="Mercado Livre"
          width="200"
          height="10"
          class="rounded-md"
        />
      </a>
    </div>

    <div class="flex-none">
      <ul class="menu menu-horizontal px-1">
        <li style="color: darkblue; font-weight: bold">
          <a
            href="./Apresentacao.vue"
            style="color: darkblue; font-weight: bold">
            Apresentação
          </a>
        </li>
        <li>
          <details style="position: relative;">
            <summary style="color: darkblue; font-weight: bold; cursor: pointer;">Categorias</summary>
            <ul
              style="
                position: absolute;
                bottom: 100%;
                left: 0;
                background-color: #fff;
                border: 1px solid #ccc;
                padding: 0.5rem;
                z-index: 50;
                min-width: 150px;
              "
            >
              <li style="color: darkblue; font-weight: bold;"><a href="#">Informática</a></li>
              <li style="color: darkblue; font-weight: bold;"><a href="#">Jogos</a></li>
              <li style="color: darkblue; font-weight: bold;"><a href="#">Vestuário</a></li>
              <li style="color: darkblue; font-weight: bold;"><a href="#">Esportes</a></li>
              <li style="color: darkblue; font-weight: bold;"><a href="#">Acessórios</a></li>
              <li style="color: darkblue; font-weight: bold;"><a href="#">Papelaria</a></li>
            </ul>
          </details>
        </li>
      </ul>
    </div>
  </div>
</template>

<script>
export default {
  name: "Navbar"
}
</script>
