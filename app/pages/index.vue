<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

// Data Fetching
const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Schema
useSeoMeta({
  title: `${b.value?.title || 'Corporate Lawyer'} | Attorney in Lahore`,
  description: 'Professional corporate legal services in Lahore. Specializing in tax and arbitration matters with a commitment to high-standard professional conduct.',
  ogTitle: `${b.value?.title || 'Corporate Lawyer'} | Attorney in Lahore`,
  ogDescription: 'Professional corporate legal services in Lahore. Specializing in tax and arbitration matters with a commitment to high-standard professional conduct.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// State
const mobileMenuOpen = ref(false)
const today = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// Helpers
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim() : '')
const fullAddress = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return b.value?.address || ''
  return [addr.street, addr.borough, addr.city, addr.country].filter(Boolean).join(', ')
})

// Contact Form State
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) return // Honeypot
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${subject}&body=${body}`
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-stone-900" style="--brand: #78350f; --brand-dark: #451a03; --brand-soft: #fef3c7; --brand-ink: #78350f;">
    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur border-b border-stone-200">
      <nav class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#top" class="text-xl font-bold tracking-tight text-stone-900">{{ b?.title || 'Corporate Lawyer' }}</a>
        <div class="hidden md:flex gap-8 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#services" class="hover:text-(--brand)">Services</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="px-4 py-2 bg-(--brand) text-white rounded-md hover:bg-(--brand-dark)">Contact Us</a>
        </div>
        <button class="md:hidden" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <!-- Hero -->
    <section id="top" class="relative py-24 sm:py-32 bg-stone-50">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-12 items-center">
        <div>
          <h1 class="text-4xl sm:text-5xl font-bold text-stone-900 leading-tight">Expert Corporate Legal Counsel in Lahore</h1>
          <p class="mt-6 text-lg text-stone-600">Providing professional arbitration and tax law expertise to businesses and individuals. Trusted legal support grounded in experience and integrity.</p>
          <div class="mt-10 flex gap-4">
            <a href="#contact" class="px-6 py-3 bg-(--brand) text-white rounded-md font-semibold hover:bg-(--brand-dark)">Schedule a Consultation</a>
            <a :href="`tel:${b?.phone}`" class="px-6 py-3 border border-stone-300 rounded-md font-semibold hover:bg-stone-100 flex items-center gap-2">
              <UIcon name="i-lucide-phone" /> {{ b?.phone }}
            </a>
          </div>
        </div>
        <div class="relative rounded-2xl overflow-hidden shadow-2xl h-80 lg:h-96">
          <img src="https://images.unsplash.com/photo-1589829545856-d138096e4922?q=80&w=1200&auto=format&fit=crop" alt="Legal services" class="w-full h-full object-cover" referrerpolicy="no-referrer" decoding="async" />
        </div>
      </div>
    </section>

    <!-- About -->
    <section id="about" class="py-24">
      <div class="mx-auto max-w-3xl px-4 sm:px-6 text-center">
        <h2 class="text-3xl font-bold text-stone-900">Dedicated Professional Representation</h2>
        <p class="mt-6 text-lg text-stone-600 leading-relaxed">Based in the heart of Gulberg, Lahore, our firm specializes in complex corporate legal matters. We pride ourselves on offering precise tax consultancy and robust arbitration services tailored to protect our clients' interests.</p>
        <p class="mt-4 text-lg text-stone-600 leading-relaxed">Our approach is defined by deep professional manners, meticulous attention to detail, and a commitment to achieving the best possible outcomes for our clients.</p>
      </div>
    </section>

    <!-- Services -->
    <section id="services" class="py-24 bg-stone-50">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <h2 class="text-3xl font-bold text-center text-stone-900">Our Legal Specializations</h2>
        <div class="mt-16 grid md:grid-cols-2 gap-8">
          <div class="bg-white p-8 rounded-xl shadow-sm border border-stone-100">
            <UIcon name="i-lucide-gavel" class="size-8 text-(--brand)" />
            <h3 class="mt-4 text-xl font-semibold">Arbitration Services</h3>
            <p class="mt-2 text-stone-600">Resolving commercial and civil disputes through professional arbitration, focusing on efficient and fair settlements outside of standard court litigation.</p>
          </div>
          <div class="bg-white p-8 rounded-xl shadow-sm border border-stone-100">
            <UIcon name="i-lucide-calculator" class="size-8 text-(--brand)" />
            <h3 class="mt-4 text-xl font-semibold">Tax Law Consultancy</h3>
            <p class="mt-2 text-stone-600">Comprehensive guidance on corporate tax compliance, planning, and regulatory matters to ensure your business operations remain legally secure.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Reviews -->
    <section id="reviews" class="py-24">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <h2 class="text-3xl font-bold text-center text-stone-900">Selected Client Reviews</h2>
        <div class="mt-16 grid md:grid-cols-2 gap-8">
          <div v-for="review in b?.user_reviews" :key="review.review_id" class="bg-stone-50 p-6 rounded-lg">
            <div class="flex items-center gap-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
              <div>
                <p class="font-semibold">{{ review.Name }}</p>
                <div class="flex text-(--brand)">
                  <UIcon v-for="n in review.Rating" :key="n" name="i-lucide-star" class="size-4" />
                </div>
              </div>
            </div>
            <p class="mt-4 text-stone-600 italic">"{{ review.text_original }}"</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact Form -->
    <section id="contact" class="py-24 bg-stone-900 text-white">
      <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
        <h2 class="text-3xl font-bold text-center">Contact Our Legal Team</h2>
        <form @submit.prevent="submitForm" class="mt-12 bg-white text-stone-900 p-8 rounded-2xl shadow-xl">
          <div class="grid md:grid-cols-2 gap-6">
            <div class="flex flex-col gap-2">
              <label for="name" class="font-medium">Name</label>
              <input id="name" v-model="form.name" required class="p-3 border rounded-md" />
            </div>
            <div class="flex flex-col gap-2">
              <label for="email" class="font-medium">Email</label>
              <input id="email" v-model="form.email" type="email" required class="p-3 border rounded-md" />
            </div>
          </div>
          <div class="mt-6 flex flex-col gap-2">
            <label for="message" class="font-medium">Message</label>
            <textarea id="message" v-model="form.message" required rows="4" class="p-3 border rounded-md"></textarea>
          </div>
          <input v-model="form.website" type="text" class="hidden" tabindex="-1" aria-hidden="true" />
          <button type="submit" class="mt-8 w-full py-4 bg-(--brand) text-white font-bold rounded-md hover:bg-(--brand-dark)">Send Enquiry via Email</button>
          <p v-if="status === 'success'" class="mt-4 text-sm text-green-600">Your email app should have opened with your message ready.</p>
        </form>
      </div>
    </section>

    <footer class="py-12 bg-stone-100 text-stone-600 text-center">
      <p class="font-semibold">{{ b?.title || 'Corporate Lawyer Lahore' }}</p>
      <p class="mt-2 text-sm">{{ fullAddress }}</p>
      <p class="mt-4 text-xs">&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
    </footer>

    <!-- Mobile Bar -->
    <div class="md:hidden fixed bottom-0 w-full bg-white border-t border-stone-200 flex p-4 gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 text-center py-3 bg-stone-100 rounded-md font-bold">Call Now</a>
      <a href="#contact" class="flex-1 text-center py-3 bg-(--brand) text-white rounded-md font-bold">Enquire</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
