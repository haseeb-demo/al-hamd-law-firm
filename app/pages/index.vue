<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// --- SEO ---
useSeoMeta({
  title: `${b.value?.title || 'Legal Services'} | Law Firm in Lahore`,
  description: 'Professional legal and tax advisory services in Lahore. Expert guidance for NTN registration, banking tax certificates, and legal compliance. Contact Al Hamd Law Firm for dedicated support.',
  ogTitle: `${b.value?.title || 'Legal Services'} | Law Firm in Lahore`,
  ogDescription: 'Professional legal and tax advisory services in Lahore. Expert guidance for NTN registration, banking tax certificates, and legal compliance.',
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

// --- Helpers ---
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const isMobileMenuOpen = ref(false)

const address = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return b.value?.address || ''
  return [addr.street, addr.borough, addr.city, addr.postal_code].filter(Boolean).join(', ')
})

const getTodayHours = () => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const today = days[new Date().getDay()]
  return b.value?.open_hours?.[today] || []
}

// --- Contact Form Logic ---
const form = ref({ name: '', email: '', phone: '', message: '' })
const status = ref<'idle' | 'success' | 'error'>('idle')

const submitForm = () => {
  const { name, email, message } = form.value
  if (!name.trim() || !email.trim() || !message.trim()) {
    status.value = 'error'
    return
  }

  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${form.value.phone}\n\nMessage:\n${message}`)
  const mailto = `mailto:${b.value?.phone ? b.value.phone : 'info@alhamdlawfirm.example'}?subject=${subject}&body=${body}`

  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #1e3a8a; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e40af;">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#top" class="text-xl font-bold text-gray-900">{{ b?.title || 'Al Hamd Law Firm' }}</a>
        <nav class="hidden md:flex gap-8 text-sm font-medium text-gray-600">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#services" class="hover:text-(--brand)">Services</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </nav>
        <a href="tel:+923261033331" class="hidden md:block bg-(--brand) text-white px-5 py-2.5 rounded-lg text-sm font-semibold hover:bg-(--brand-dark)">Call Now</a>
        <button class="md:hidden" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </div>
    </header>

    <!-- Mobile Menu -->
    <div v-if="isMobileMenuOpen" class="md:hidden absolute w-full bg-white border-b border-gray-100 p-4 space-y-4">
      <a href="#about" class="block py-2" @click="isMobileMenuOpen = false">About</a>
      <a href="#services" class="block py-2" @click="isMobileMenuOpen = false">Services</a>
      <a href="#contact" class="block py-2" @click="isMobileMenuOpen = false">Contact</a>
    </div>

    <main id="top" class="scroll-mt-20">
      
      <!-- Hero -->
      <section class="py-20 sm:py-32 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 text-center">
          <h1 class="text-4xl sm:text-6xl font-extrabold text-gray-900 tracking-tight mb-6">Expert Legal Counsel in Lahore</h1>
          <p class="text-lg text-gray-600 max-w-2xl mx-auto mb-10">Dedicated professional legal services specializing in tax certificates, corporate registration, and high-court advocacy.</p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <a href="#contact" class="bg-(--brand) text-white px-8 py-4 rounded-lg font-semibold hover:bg-(--brand-dark)">Schedule a Consultation</a>
            <a href="tel:+923261033331" class="bg-white border border-gray-200 px-8 py-4 rounded-lg font-semibold hover:bg-gray-50">Call {{ b?.phone }}</a>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 max-w-5xl mx-auto px-4 sm:px-6">
        <h2 class="text-3xl font-bold mb-8">Professional Legal Advocacy</h2>
        <div class="grid md:grid-cols-2 gap-12 text-gray-600">
          <p>Al Hamd Law Firm provides comprehensive legal support, led by experienced advocates. We pride ourselves on navigating complex bureaucratic and legal frameworks to secure successful outcomes for our clients.</p>
          <p>Whether you require assistance with FBR NTN registration, banking sector documentation, or high-court representation, our practice is built on transparency, cooperation, and expert procedural guidance.</p>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <h2 class="text-3xl font-bold mb-12 text-center">Our Expertise</h2>
          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-xl shadow-sm border border-gray-100">
              <UIcon name="i-lucide-file-text" class="size-8 text-(--brand) mb-4" />
              <h3 class="text-xl font-semibold mb-3">Tax Certificate Assistance</h3>
              <p class="text-sm text-gray-600">Professional assistance in obtaining National Tax Certificates and fulfilling banking compliance requirements.</p>
            </div>
            <div class="bg-white p-8 rounded-xl shadow-sm border border-gray-100">
              <UIcon name="i-lucide-building" class="size-8 text-(--brand) mb-4" />
              <h3 class="text-xl font-semibold mb-3">Corporate Registration</h3>
              <p class="text-sm text-gray-600">Specialized guidance for FBR NTN registration for welfare societies and corporate entities.</p>
            </div>
            <div class="bg-white p-8 rounded-xl shadow-sm border border-gray-100">
              <UIcon name="i-lucide-gavel" class="size-8 text-(--brand) mb-4" />
              <h3 class="text-xl font-semibold mb-3">Advocacy Services</h3>
              <p class="text-sm text-gray-600">Representation and guidance for High Court matters with a commitment to clear and effective client communication.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 max-w-7xl mx-auto px-4 sm:px-6">
        <h2 class="text-3xl font-bold mb-12 text-center">Selected Client Reviews</h2>
        <div class="grid md:grid-cols-2 gap-8">
          <div v-for="review in b?.user_reviews || []" :key="review.review_id" class="p-6 border border-gray-100 rounded-xl">
            <div class="flex items-center gap-3 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
              <div>
                <p class="font-semibold">{{ review.Name }}</p>
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" />
                </div>
              </div>
            </div>
            <p class="text-gray-600 text-sm line-clamp-4">{{ review.text_original }}</p>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 bg-gray-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Let's Discuss Your Legal Needs</h2>
            <p class="text-gray-400 mb-8">Professional guidance is one consultation away. Use the form to send us an enquiry, or contact us directly using the details below.</p>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ address }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</p>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-white text-gray-900 p-8 rounded-xl shadow-lg">
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="form.name" required class="w-full border border-gray-300 p-2 rounded" />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="form.email" type="email" required class="w-full border border-gray-300 p-2 rounded" />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required class="w-full border border-gray-300 p-2 rounded h-32"></textarea>
            </div>
            <button type="submit" class="w-full bg-(--brand) text-white py-3 rounded-lg font-bold">Send Enquiry</button>
            <p class="text-xs text-gray-500 mt-4 text-center">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>

    </main>

    <!-- Sticky Mobile Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-gray-200 p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a href="tel:+923261033331" class="flex-1 flex justify-center items-center py-3 bg-gray-100 rounded-lg font-bold text-sm">Call</a>
      <a href="#contact" class="flex-1 flex justify-center items-center py-3 bg-(--brand) text-white rounded-lg font-bold text-sm">Enquire</a>
    </div>

    <footer class="py-10 text-center text-sm text-gray-500 border-t border-gray-100">
      &copy; {{ new Date().getFullYear() }} {{ b?.title || 'Al Hamd Law Firm' }}. All rights reserved.
    </footer>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
html { scroll-padding-top: 5rem; }
</style>
