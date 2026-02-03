<template>
  <section class="company-logos-section">
    <div class="company-logos-container">
      <img
        v-for="i in 7"
        :key="i"
        :src="getLogo(i)"
        :alt="`Company Logo ${i}`"
        class="company-logo"
      />
    </div>
  </section>
</template>

<script>
export default {
  name: 'CompanyLogos',
  methods: {
    getLogo(index) {
      return new URL(`../assets/company-logos/Logo-${index}.png`, import.meta.url).href
    },
  },
}
</script>

<style scoped>
/* ===== COMPANY LOGOS SECTION ===== */
.company-logos-section {
  position: relative;
  z-index: 1;
  /* border: 2px solid black; */
}

/* same size as feature section */
.company-logos-container {
  width: 1000px;
  height: 130px;
  margin: 15px auto;

  display: flex;
  align-items: center;
  justify-content: space-between;
}

/* logos */
.company-logo {
  max-height: 80px;
  width: auto;
  opacity: 0.8;
  transition: opacity 0.3s ease;
}

.company-logo:hover {
  opacity: 1;
}
</style>
