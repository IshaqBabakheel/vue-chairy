<template>
  <Header />
  <HeroSection />
  <FeatureSection />
  <CompanyLogos />
  <FeatureProducts />
  <TopCategories />
  <OurProducts />
  <Testimonial />
  <RecentlyAdded />
  <Footer />
</template>

<script>
import CompanyLogos from '../components/CompanyLogos.vue'
import FeatureProducts from '../components/FeatureProducts.vue'
import FeatureSection from '../components/FeatureSection.vue'
import Footer from '../components/Footer.vue'
import Header from '../components/Header.vue'
import HeroSection from '../components/HeroSection.vue'
import OurProducts from '../components/OurProducts.vue'
import RecentlyAdded from '../components/RecentlyAdded.vue'
import Testimonial from '../components/Testimonial.vue'
import TopCategories from '../components/TopCategories.vue'

export default {
  name: 'Home',
  components: {
    Header,
    HeroSection,
    FeatureSection,
    CompanyLogos,
    FeatureProducts,
    TopCategories,
    OurProducts,
    Testimonial,
    RecentlyAdded,
    Footer,
  },
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
}

body {
  background-color: #ffffff;
}

.main-content {
  min-height: calc(100vh - 204px); /* Adjust based on header height */
}
</style>
