<script setup lang="ts">
/**
 * Martinez Brothers Plumbing - Professional Landing Page
 * Built with Nuxt 4, Nuxt UI v4, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Normalization ---

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source for business facts
const b = computed(() => live.value)

// Defensive helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Martinez Brothers Plumbing')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'New Orleans')
const phone = computed(() => cleanString(b.value?.phone))
const email = computed(() => safeArray<string>(b.value?.emails)?.[0] || '')
const rating = computed(() => safeNumber(b.value?.review_rating))
const reviewCount = computed(() => safeNumber(b.value?.review_count))

// --- SEO & Metadata ---

useSeoMeta({
  title: `${businessTitle.value} | Expert Plumbers in ${city.value}, LA`,
  description: `Martinez Brothers Plumbing provides professional drain cleaning, leak detection, and water heater services in ${city.value}. High-rated local experts for home and business plumbing.`,
  ogTitle: `${businessTitle.value} | Professional Plumbing Services`,
  ogDescription: `Trusted plumbing repairs and installations in ${city.value}. Rated ${rating.value}/5 by the local community.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Mandatory Open Graph declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessTitle.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longtitude || b.value?.longitude
    },
    telephone: phone.value,
    ratingValue: rating.value,
    reviewCount: reviewCount.value,
    priceRange: b.value?.price_range || '$$'
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// --- State & Interaction ---

const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]

  // Close menu on ESC
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const toggleMenu = () => isMenuOpen.value = !isMenuOpen.value
const closeMenu = () => isMenuOpen.value = false

// Image handling
const mainImages = computed(() => {
  const imgs = safeArray<{ image: string, title?: string }>(b.value?.images)
  const thumb = b.value?.thumbnail
  const result = imgs.map(i => i.image).filter(Boolean)
  if (thumb && !result.includes(thumb)) result.unshift(thumb)
  return [...new Set(result)].slice(0, 9)
})

const handleImageError = (e: Event) => {
  (e.target as HTMLImageElement).style.display = 'none'
}

// Reviews logic
const allReviews = computed(() => {
  const standard = safeArray<any>(b.value?.user_reviews)
  const extended = safeArray<any>(b.value?.user_reviews_extended)
  const combined = [...standard, ...extended]
  const unique = new Map()
  combined.forEach(r => {
    const id = r.review_id || r.Name + r.published_at
    if (id && !unique.has(id)) unique.set(id, r)
  })
  return Array.from(unique.values())
    .filter(r => cleanString(r.text_original || r.Description || r.text_translated))
    .slice(0, 6)
})

// Contact Form State
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

const validateForm = () => {
  let isValid = true
  formErrors.name = !form.name.trim() ? 'Name is required' : ''
  formErrors.email = !/^\S+@\S+\.\S+$/.test(form.email) ? 'Valid email is required' : ''
  formErrors.message = !form.message.trim() ? 'Message is required' : ''
  
  if (formErrors.name || formErrors.email || formErrors.message) isValid = false
  return isValid
}

const handleContactSubmit = () => {
  if (form.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'
  
  const recipient = email.value || 'martinezbrothersplumbing@gmail.com' // Fallback for mailto if data missing
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }, 400)
}

// Opening Hours Processing
const hoursList = computed(() => {
  const h = b.value?.open_hours || {}
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return days.map(day => ({
    day,
    hours: h[day] || 'Closed'
  }))
})

// Navigation Items
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)"
       style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0c4a6e;">
    
    <!-- Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-100 bg-(--brand) text-white px-4 py-2 rounded-md">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-gray-100 shadow-sm">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between" aria-label="Main Navigation">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center shadow-md shadow-sky-200">
            <UIcon name="i-lucide-wrench" class="size-6 text-white" />
          </div>
          <span class="text-xl font-bold tracking-tight text-gray-900">
            {{ businessTitle }}
          </span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             class="text-sm font-medium text-gray-600 hover:text-(--brand) transition-colors">
            {{ link.name }}
          </a>
          <UButton v-if="phone" :to="`tel:${phone}`" color="neutral" variant="solid" 
                   class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full px-6 transition-all shadow-sm">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="toggleMenu" 
                class="md:hidden p-2 rounded-md text-gray-600 hover:bg-gray-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <span class="sr-only">Toggle menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <transition enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-4" enter-to-class="opacity-100 translate-y-0"
                  leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-20 left-0 w-full bg-white border-b border-gray-100 shadow-xl px-4 py-6 space-y-4">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="closeMenu"
             class="block text-lg font-semibold text-gray-800 py-2 border-b border-gray-50 last:border-0">
            {{ link.name }}
          </a>
          <div class="pt-4 grid grid-cols-2 gap-4">
            <UButton v-if="phone" :to="`tel:${phone}`" icon="i-lucide-phone" block
                     class="bg-(--brand) hover:bg-(--brand-dark) text-white py-3">
              Call
            </UButton>
            <UButton href="#contact" variant="outline" block @click="closeMenu"
                     class="border-(--brand) text-(--brand-ink) py-3">
              Enquire
            </UButton>
          </div>
        </div>
      </transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-white pt-12 pb-20 md:pt-24 md:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="max-w-2xl text-center lg:text-left">
              <UBadge v-if="b?.category" variant="soft" size="lg" 
                      class="mb-6 rounded-full px-4 py-1 bg-(--brand-soft) text-(--brand-ink) font-semibold uppercase tracking-wider">
                {{ b.category }} • {{ city }}
              </UBadge>
              <h1 class="text-4xl md:text-6xl font-extrabold text-gray-900 tracking-tight leading-tight text-balance">
                Professional Plumbing Excellence in <span class="text-(--brand)">New Orleans</span>
              </h1>
              <p class="mt-6 text-lg md:text-xl text-gray-600 leading-relaxed text-pretty">
                Reliable, high-quality plumbing solutions for your home and business. From emergency drain cleaning to tankless water heater installations, our expert team ensures your pipes flow perfectly.
              </p>
              
              <div class="mt-10 flex flex-wrap justify-center lg:justify-start gap-4">
                <UButton v-if="phone" :to="`tel:${phone}`" size="xl" icon="i-lucide-phone"
                         class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 h-14 rounded-xl shadow-lg transition-transform hover:-translate-y-1">
                  Get Immediate Help
                </UButton>
                <UButton href="#contact" size="xl" variant="outline"
                         class="h-14 px-8 rounded-xl border-gray-200 text-gray-700 hover:bg-gray-50 hover:border-(--brand) transition-all">
                  Request a Quote
                </UButton>
              </div>

              <div v-if="rating" class="mt-8 flex items-center justify-center lg:justify-start gap-4">
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                         :class="['size-5', i <= Math.floor(rating) ? 'fill-current' : 'opacity-30']" />
                </div>
                <span class="text-sm font-medium text-gray-600">
                  <strong class="text-gray-900">{{ rating }}/5</strong> based on {{ reviewCount }} reviews
                </span>
              </div>
            </div>

            <!-- Hero Image Composition -->
            <div class="relative lg:h-[500px]">
              <div class="absolute -top-12 -right-12 size-64 bg-(--brand-soft) rounded-full blur-3xl opacity-50 -z-10"></div>
              <div class="relative h-full rounded-2xl overflow-hidden shadow-2xl ring-1 ring-gray-100">
                <img v-if="mainImages[0]" :src="mainImages[0]" 
                     class="w-full h-full object-cover" 
                     :alt="`${businessTitle} - Plumbing experts in New Orleans`"
                     fetchpriority="high" loading="eager" referrerpolicy="no-referrer" @error="handleImageError">
                <div v-else class="w-full h-full bg-linear-to-br from-sky-50 to-white flex items-center justify-center">
                  <UIcon name="i-lucide-wrench" class="size-32 text-(--brand) opacity-20" />
                </div>
              </div>
              <!-- Floating Highlight -->
              <div class="absolute bottom-6 -left-6 md:left-6 bg-white p-6 rounded-xl shadow-xl border border-gray-50 flex items-center gap-4 max-w-xs animate-bounce md:animate-none">
                <div class="size-12 rounded-full bg-green-50 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-check-circle" class="size-6 text-green-600" />
                </div>
                <div>
                  <p class="text-xs font-bold text-gray-400 uppercase tracking-widest">Available Now</p>
                  <p class="text-sm font-semibold text-gray-900">Expert Troubleshooting & Repair</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="bg-gray-50 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="flex flex-col items-center text-center">
              <span class="text-3xl font-extrabold text-gray-900">{{ rating || '4.9' }}</span>
              <span class="text-sm font-medium text-gray-500 uppercase tracking-wide mt-1">Average Rating</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <span class="text-3xl font-extrabold text-gray-900">{{ reviewCount || '60+' }}</span>
              <span class="text-sm font-medium text-gray-500 uppercase tracking-wide mt-1">Happy Clients</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <span class="text-3xl font-extrabold text-gray-900">Local</span>
              <span class="text-sm font-medium text-gray-500 uppercase tracking-wide mt-1">{{ city }} Experts</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <span class="text-3xl font-extrabold text-gray-900">100%</span>
              <span class="text-sm font-medium text-gray-500 uppercase tracking-wide mt-1">Onsite Service</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About & Expertise -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div class="relative group">
              <img v-if="mainImages[1]" :src="mainImages[1]" class="rounded-2xl shadow-xl w-full aspect-4/3 object-cover transition-transform duration-500 group-hover:scale-[1.02]" 
                   loading="lazy" referrerpolicy="no-referrer" @error="handleImageError">
              <div v-else class="aspect-4/3 bg-gray-100 rounded-2xl flex items-center justify-center">
                 <UIcon name="i-lucide-home" class="size-20 text-gray-300" />
              </div>
              <div class="absolute -bottom-6 -right-6 hidden sm:block bg-white p-4 rounded-xl shadow-lg border border-gray-100 italic text-gray-600 text-sm max-w-[240px]">
                "Nathaniel clear estimate and completed the repairs next day, project stayed on schedule."
              </div>
            </div>
            <div>
              <h2 class="text-3xl font-bold text-gray-900">Dedicated to Excellence: The Martinez Difference</h2>
              <div class="mt-6 space-y-6 text-gray-600 text-lg leading-relaxed">
                <p>
                  At <strong class="text-gray-900">{{ businessTitle }}</strong>, we understand that plumbing issues can happen at the most inconvenient times. Our team, frequently praised for being knowledgeable, prompt, and easy to work with, brings years of experience to every job in the New Orleans area.
                </p>
                <p>
                  Reviewers like Kevin and Michele consistently highlight our <strong>smart troubleshooting</strong> approach. Whether it's a tricky hose bib replacement in a crawl space or a complex remodel reroute, we focus on practical solutions that minimize damage and maximize efficiency.
                </p>
                <div class="grid sm:grid-cols-2 gap-4 pt-4">
                  <div class="flex items-center gap-3">
                    <div class="size-8 rounded-full bg-sky-50 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-check" class="size-5 text-(--brand)" />
                    </div>
                    <span class="text-sm font-semibold text-gray-700">Clear Upfront Estimates</span>
                  </div>
                  <div class="flex items-center gap-3">
                    <div class="size-8 rounded-full bg-sky-50 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-check" class="size-5 text-(--brand)" />
                    </div>
                    <span class="text-sm font-semibold text-gray-700">Skilled & Polite Crew</span>
                  </div>
                  <div class="flex items-center gap-3">
                    <div class="size-8 rounded-full bg-sky-50 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-check" class="size-5 text-(--brand)" />
                    </div>
                    <span class="text-sm font-semibold text-gray-700">Honest Second Opinions</span>
                  </div>
                  <div class="flex items-center gap-3">
                    <div class="size-8 rounded-full bg-sky-50 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-check" class="size-5 text-(--brand)" />
                    </div>
                    <span class="text-sm font-semibold text-gray-700">Attic Rerouting Experts</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-gray-900">Complete Plumbing Solutions</h2>
            <p class="mt-4 text-gray-600 text-lg">We offer a wide range of services for residential and commercial properties across New Orleans.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="bg-white p-8 rounded-2xl border border-gray-100 shadow-sm hover:shadow-md transition-all group">
              <div class="size-14 bg-blue-50 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-droplets" class="size-8 text-(--brand) group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold text-gray-900">Drain & Pipe Repair</h3>
              <p class="mt-4 text-gray-600 leading-relaxed">Fast clearing of clogs in bathtubs, showers, and toilets. Our team responds quickly to backups to keep your system flowing properly.</p>
            </div>
            <!-- Service 2 -->
            <div class="bg-white p-8 rounded-2xl border border-gray-100 shadow-sm hover:shadow-md transition-all group">
              <div class="size-14 bg-blue-50 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-flame" class="size-8 text-(--brand) group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold text-gray-900">Water Heater Services</h3>
              <p class="mt-4 text-gray-600 leading-relaxed">Certified expertise in tankless water heater installations for better efficiency and steady hot water throughout your home.</p>
            </div>
            <!-- Service 3 -->
            <div class="bg-white p-8 rounded-2xl border border-gray-100 shadow-sm hover:shadow-md transition-all group">
              <div class="size-14 bg-blue-50 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-search" class="size-8 text-(--brand) group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold text-gray-900">Leak Detection & Repiping</h3>
              <p class="mt-4 text-gray-600 leading-relaxed">Advanced slab leak detection and smart rerouting solutions through the attic to prevent future structural issues and water damage.</p>
            </div>
            <!-- Service 4 -->
            <div class="bg-white p-8 rounded-2xl border border-gray-100 shadow-sm hover:shadow-md transition-all group">
              <div class="size-14 bg-blue-50 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-layout" class="size-8 text-(--brand) group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold text-gray-900">Remodel Plumbing</h3>
              <p class="mt-4 text-gray-600 leading-relaxed">Professional installation for bathroom and kitchen remodels. We make sure connection lines look clean and connections are secure.</p>
            </div>
            <!-- Service 5 -->
            <div class="bg-white p-8 rounded-2xl border border-gray-100 shadow-sm hover:shadow-md transition-all group">
              <div class="size-14 bg-blue-50 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-waves" class="size-8 text-(--brand) group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold text-gray-900">Hose Bibs & Fixtures</h3>
              <p class="mt-4 text-gray-600 leading-relaxed">Expert installation and replacement of outdoor hose bibs and indoor faucets with a focus on smart access and high-quality fittings.</p>
            </div>
            <!-- Service 6 -->
            <div class="bg-white p-8 rounded-2xl border border-gray-100 shadow-sm hover:shadow-md transition-all group">
              <div class="size-14 bg-blue-50 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-building" class="size-8 text-(--brand) group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold text-gray-900">Commercial Plumbing</h3>
              <p class="mt-4 text-gray-600 leading-relaxed">Dependable plumbing maintenance and repair for businesses in the New Orleans area. Solid workmanship with minimal disruption.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div class="max-w-xl">
              <h2 class="text-3xl font-bold text-gray-900">Trusted by Your Neighbors</h2>
              <p class="mt-4 text-gray-600 text-lg">Read why hundreds of customers in New Orleans choose us for their plumbing needs.</p>
            </div>
            <div class="flex items-center gap-4 bg-(--brand-soft) px-6 py-3 rounded-xl border border-sky-100 shrink-0">
              <div class="text-center">
                <p class="text-2xl font-bold text-(--brand-ink)">{{ rating }}/5</p>
                <p class="text-xs font-semibold text-(--brand-ink) opacity-70">Rating</p>
              </div>
              <div class="w-px h-10 bg-sky-200"></div>
              <div class="text-center">
                <p class="text-2xl font-bold text-(--brand-ink)">{{ reviewCount }}</p>
                <p class="text-xs font-semibold text-(--brand-ink) opacity-70">Reviews</p>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in allReviews" :key="review.review_id" 
                 class="bg-white p-8 rounded-2xl border border-gray-100 shadow-xs flex flex-col">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" 
                         :placeholder="review.Name?.charAt(0)" class="bg-gray-100 border border-white shadow-sm" />
                <div>
                  <p class="font-bold text-gray-900 text-sm">{{ review.Name }}</p>
                  <p class="text-xs text-gray-500">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex text-yellow-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                       :class="['size-4', i <= review.Rating ? 'fill-current' : 'opacity-20']" />
              </div>
              <blockquote class="text-gray-700 text-sm leading-relaxed grow line-clamp-6">
                "{{ review.text_original || review.Description }}"
              </blockquote>
            </div>
          </div>

          <div class="mt-12 text-center">
            <UButton :to="b?.link" target="_blank" rel="noopener noreferrer" variant="ghost" icon="i-lucide-external-link"
                     class="text-(--brand-ink) font-semibold hover:bg-(--brand-soft)">
              Read all Google Reviews
            </UButton>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="mainImages.length >= 3" class="py-24 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-gray-900 text-center mb-12">Quality Work in Progress</h2>
          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
            <div v-for="(img, idx) in mainImages" :key="idx" 
                 :class="['relative rounded-xl overflow-hidden shadow-sm group', idx === 0 ? 'md:col-span-2 md:row-span-2' : '']">
              <img :src="img" class="w-full h-full object-cover aspect-square transition-transform duration-700 group-hover:scale-110" 
                   :alt="`${businessTitle} - Plumbing Project Gallery`" loading="lazy" referrerpolicy="no-referrer" @error="handleImageError">
              <div class="absolute inset-0 bg-black/20 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
                <UIcon name="i-lucide-maximize-2" class="text-white size-8" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-gray-900 text-center mb-12">Frequently Asked Questions</h2>
          <UAccordion :items="[
            { label: 'Do you offer emergency plumbing services?', content: 'Yes, we provide prompt plumbing responses in New Orleans. As Nathaniel mentioned in several reviews, we can often arrive within 30-40 minutes for major clogs or urgent repairs.' },
            { label: 'What types of water heaters do you install?', content: 'We specialize in both traditional and tankless water heater setups. Tankless systems are popular for their efficiency and steady hot water supply.' },
            { label: 'Can you help with plumbing for a kitchen or bathroom remodel?', content: 'Absolutely. We frequently work on remodels, ensuring all new plumbing lines and fixtures are installed professionally and look clean, even if the pipes are exposed.' },
            { label: 'How do you handle slab leaks?', content: 'We offer advanced leak detection and often recommend rerouting lines through the attic. This is a practical, long-term solution that avoids excessive floor damage.' },
            { label: 'Do you provide onsite estimates?', content: 'Yes, Nathaniel or Barry typically come onsite to inspect the issue and provide a clear, fair estimate before any work begins.' }
          ]" multiple variant="ghost" class="border-t border-gray-100" />
        </div>
      </section>

      <!-- Location & Hours -->
      <section id="location" class="py-24 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-start">
            <!-- Details Column -->
            <div class="space-y-8">
              <div>
                <h2 class="text-3xl font-bold text-gray-900">Find Us in {{ city }}</h2>
                <p class="mt-4 text-gray-600 text-lg">Located in Little Woods, serving the entire New Orleans area with pride.</p>
              </div>

              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h3 class="font-bold text-gray-900">Service Address</h3>
                    <address class="mt-1 text-gray-600 not-italic leading-relaxed">
                      {{ b?.complete_address?.street }}<br>
                      {{ b?.complete_address?.city }}, {{ b?.complete_address?.state }} {{ b?.complete_address?.postal_code }}
                    </address>
                  </div>
                </div>
                
                <div class="flex items-start gap-4">
                  <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
                  </div>
                  <div class="w-full">
                    <h3 class="font-bold text-gray-900">Business Hours</h3>
                    <ul class="mt-3 divide-y divide-gray-100 bg-white rounded-xl border border-gray-100 overflow-hidden">
                      <li v-for="item in hoursList" :key="item.day" 
                          :class="['px-4 py-2 text-sm flex justify-between items-center', todayDay === item.day ? 'bg-(--brand-soft) font-bold text-(--brand-ink)' : 'text-gray-600']">
                        <span>{{ item.day }}</span>
                        <span>{{ item.hours }}</span>
                      </li>
                    </ul>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map Column -->
            <div class="h-[500px] bg-gray-200 rounded-3xl overflow-hidden shadow-xl ring-1 ring-gray-100 relative">
              <iframe v-if="b?.latitude && (b?.longtitude || b?.longitude)"
                class="w-full h-full border-0 grayscale hover:grayscale-0 transition-all duration-700"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/place?key=&q=${b.latitude},${b.longtitude || b.longitude}`"
              ></iframe>
              <div class="absolute bottom-6 left-6 right-6">
                <UButton :to="b?.link" target="_blank" rel="noopener noreferrer" block size="xl" icon="i-lucide-navigation"
                         class="bg-white text-gray-900 hover:bg-gray-50 shadow-2xl rounded-2xl py-4 font-bold border border-gray-100">
                  Open in Maps
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-20 items-center">
            <div>
              <h2 class="text-4xl font-extrabold text-gray-900">Get a Free Estimate</h2>
              <p class="mt-6 text-lg text-gray-600 leading-relaxed">
                Need reliable plumbing repairs or have a question about our services? Nathaniel and Barry are ready to help. Fill out the form or give us a call directly.
              </p>
              
              <div class="mt-12 space-y-8">
                <a v-if="phone" :href="`tel:${phone}`" class="flex items-center gap-6 group">
                  <div class="size-16 bg-(--brand-soft) rounded-2xl flex items-center justify-center shrink-0 group-hover:bg-(--brand) transition-colors">
                    <UIcon name="i-lucide-phone" class="size-8 text-(--brand) group-hover:text-white" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-gray-400 uppercase tracking-widest">Call Now</p>
                    <p class="text-xl font-bold text-gray-900 group-hover:text-(--brand) transition-colors">{{ phone }}</p>
                  </div>
                </a>
                
                <div v-if="email" class="flex items-center gap-6 group">
                  <div class="size-16 bg-(--brand-soft) rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-8 text-(--brand)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-gray-400 uppercase tracking-widest">Email Us</p>
                    <p class="text-xl font-bold text-gray-900 break-all">{{ email }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white p-8 md:p-10 rounded-3xl shadow-2xl border border-gray-100 relative">
              <div class="absolute -top-10 -right-10 size-40 bg-(--brand-soft) rounded-full blur-3xl opacity-50 -z-10"></div>
              
              <form v-if="formStatus !== 'success'" @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input type="text" v-model="form.website" tabindex="-1" autocomplete="off">
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-gray-700 ml-1">Your Name *</label>
                    <input id="name" type="text" v-model="form.name" required maxlength="100" autocomplete="name"
                           :class="['w-full bg-gray-50 border-0 rounded-xl px-4 py-3 focus:ring-2 focus:ring-(--brand) transition-all', formErrors.name ? 'ring-2 ring-red-500' : '']">
                    <p v-if="formErrors.name" class="text-xs text-red-500 font-medium ml-1">{{ formErrors.name }}</p>
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-gray-700 ml-1">Email Address *</label>
                    <input id="email" type="email" v-model="form.email" required maxlength="254" autocomplete="email"
                           :class="['w-full bg-gray-50 border-0 rounded-xl px-4 py-3 focus:ring-2 focus:ring-(--brand) transition-all', formErrors.email ? 'ring-2 ring-red-500' : '']">
                    <p v-if="formErrors.email" class="text-xs text-red-500 font-medium ml-1">{{ formErrors.email }}</p>
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="tel" class="text-sm font-bold text-gray-700 ml-1">Phone Number (Optional)</label>
                  <input id="tel" type="tel" v-model="form.phone" maxlength="30" autocomplete="tel"
                         class="w-full bg-gray-50 border-0 rounded-xl px-4 py-3 focus:ring-2 focus:ring-(--brand) transition-all">
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-gray-700 ml-1">How can we help? *</label>
                  <textarea id="message" v-model="form.message" rows="4" required maxlength="2000"
                            :class="['w-full bg-gray-50 border-0 rounded-xl px-4 py-3 focus:ring-2 focus:ring-(--brand) transition-all resize-none', formErrors.message ? 'ring-2 ring-red-500' : '']"></textarea>
                  <p v-if="formErrors.message" class="text-xs text-red-500 font-medium ml-1">{{ formErrors.message }}</p>
                </div>

                <div class="pt-4">
                  <p class="text-xs text-gray-400 mb-4 text-center">This form opens your email app with your message ready to send.</p>
                  <UButton type="submit" size="xl" block :loading="formStatus === 'sending'" icon="i-lucide-send"
                           class="bg-(--brand) hover:bg-(--brand-dark) text-white py-4 rounded-xl font-bold shadow-lg shadow-sky-100 transition-transform active:scale-[0.98]">
                    Send My Enquiry
                  </UButton>
                </div>
              </form>

              <!-- Success State -->
              <div v-else class="text-center py-12 space-y-6" aria-live="polite">
                <div class="size-20 bg-green-50 text-green-600 rounded-full flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check-circle" class="size-12" />
                </div>
                <h3 class="text-2xl font-bold text-gray-900">Email App Opened!</h3>
                <p class="text-gray-600">Your default email application should have opened with your message. If it didn't, please contact us directly at <strong class="text-gray-900">{{ email || phone }}</strong>.</p>
                <UButton variant="outline" @click="formStatus = 'idle'" class="border-gray-200">Go Back</UButton>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12">
          <div>
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-(--brand) rounded-md flex items-center justify-center">
                <UIcon name="i-lucide-wrench" class="size-5 text-white" />
              </div>
              <span class="text-xl font-bold text-white tracking-tight">{{ businessTitle }}</span>
            </div>
            <p class="text-sm leading-relaxed">
              Professional plumbing experts serving {{ city }} and surrounding areas. Dedicated to honest, smart, and efficient repairs for your home or business.
            </p>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Navigation</h4>
            <ul class="space-y-3 text-sm">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-(--brand) transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Contact Details</h4>
            <ul class="space-y-4 text-sm">
              <li v-if="phone" class="flex items-start gap-3">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-(--brand)" />
                <a :href="`tel:${phone}`" class="hover:text-white">{{ phone }}</a>
              </li>
              <li v-if="b?.complete_address" class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-(--brand)" />
                <span>{{ b.complete_address.street }}, {{ b.complete_address.city }}, {{ b.complete_address.state }}</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Quick Link</h4>
            <UButton :to="b?.link" target="_blank" rel="noopener noreferrer" variant="soft" icon="i-lucide-star"
                     class="bg-gray-800 hover:bg-gray-700 text-white border-0 py-3 w-full justify-center">
              Review Us on Google
            </UButton>
          </div>
        </div>

        <div class="mt-20 pt-8 border-t border-gray-800 text-center text-xs">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved. New Orleans, Louisiana.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-100 px-4 py-4 bg-white/95 backdrop-blur-md border-t border-gray-100 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton v-if="phone" :to="`tel:${phone}`" block size="xl" icon="i-lucide-phone"
               class="bg-(--brand) text-white rounded-xl grow font-bold h-14">
        Call
      </UButton>
      <UButton v-if="b?.link" :to="b.link" target="_blank" block size="xl" icon="i-lucide-navigation"
               class="bg-gray-900 text-white rounded-xl grow font-bold h-14">
        Map
      </UButton>
    </div>
  </div>
</template>

<style>
/* Nuxt UI Overrides */
:root {
  --ui-primary: var(--brand);
}

.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
  .animate-bounce {
    animation: none;
  }
}
</style>
