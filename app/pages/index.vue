<script setup lang="ts">
/**
 * Martinez Brothers Plumbing - Professional Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

// 1. Data Fetching & Single Source of Truth
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Embedded fallback for SSR and robustness
const fallback = {
  "longitude": -89.9780629,
  "title": "Martinez Brothers Plumbing",
  "category": "Plumber",
  "address": "7080 Read Blvd #5650, New Orleans, LA 70127",
  "phone": "(504) 688-4013",
  "review_count": 68,
  "review_rating": 4.9,
  "latitude": 30.0394655,
  "longtitude": -89.9780629,
  "timezone": "America/Chicago",
  "complete_address": {
    "city": "New Orleans",
    "postal_code": "70127",
    "state": "Louisiana",
    "country": "US"
  }
}

const b = computed(() => live.value || fallback)

// 2. Helpers & Normalization
const cleanStr = (val: unknown) => typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
const isNonEmpty = (val: unknown) => !!cleanStr(val)
const safeArr = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

const businessName = computed(() => b.value?.title || 'Martinez Brothers Plumbing')
const city = computed(() => b.value?.complete_address?.city || 'New Orleans')
const category = computed(() => b.value?.category || 'Plumber')

// 3. UI State
const isMenuOpen = ref(false)
const isMounted = ref(false)
const today = ref<string | null>(null)

// Form State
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

onMounted(() => {
  isMounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// 4. SEO & Metadata
useSeoMeta({
  title: `${businessName.value} | Expert ${category.value} in ${city.value}, LA`,
  description: `Reliable ${category.value} serving ${city.value}. rated ${b.value?.review_rating} stars by ${b.value?.review_count} customers. Specialists in leak detection, drain cleaning, and emergency repairs.`,
  ogTitle: `${businessName.value} | Professional Plumbing Services`,
  ogDescription: `Trusted local plumbing experts in ${city.value}. Quality workmanship and honest pricing.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image Declarations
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

// 5. Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || b.value?.address,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count,
    priceRange: '$$'
  })
])

// 6. Navigation & Logic
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

const services = [
  { title: 'Emergency Repairs', desc: 'Fast response for urgent leaks, pipe bursts, and overflowing drains.', icon: 'i-lucide-alert-triangle' },
  { title: 'Drain Cleaning', desc: 'Professional clearing of tough clogs in sinks, tubs, and main sewer lines.', icon: 'i-lucide-droplets' },
  { title: 'Leak Detection', desc: 'Advanced troubleshooting to find hidden water leaks and slab leak issues.', icon: 'i-lucide-search' },
  { title: 'Fixture Installation', desc: 'Expert installation of faucets, utility tubs, and high-quality fittings.', icon: 'i-lucide-wrench' },
  { title: 'Water Heaters', desc: 'Specialists in tankless water heater upgrades and efficient hot water solutions.', icon: 'i-lucide-flame' },
  { title: 'Repiping & Remodels', desc: 'Comprehensive plumbing support for home renovations and line rerouting.', icon: 'i-lucide-git-branch' }
]

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// Form Logic
const validateForm = () => {
  let valid = true
  formErrors.name = !form.name.trim() ? 'Name is required' : ''
  formErrors.email = !/^\S+@\S+\.\S+$/.test(form.email) ? 'Valid email required' : ''
  formErrors.message = !form.message.trim() ? 'Message is required' : ''
  
  if (formErrors.name || formErrors.email || formErrors.message) valid = false
  return valid
}

const handleSubmit = () => {
  if (form.website) { // Honeypot
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'N/A'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'martinezplumbingnola@gmail.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// Map URL
const mapQuery = computed(() => {
  const addr = b.value?.address || `${city.value}, LA`
  return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_IFRAME_GEN&q=${encodeURIComponent(addr)}`
})

const googleMapsUrl = computed(() => {
  if (b.value?.latitude && (b.value?.longitude || b.value?.longtitude)) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.latitude},${b.value.longitude || b.value.longtitude}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value?.address || '')}`
})
</script>

<template>
  <div 
    class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100"
    style="
      --brand: #2563eb; 
      --brand-dark: #1d4ed8; 
      --brand-soft: #eff6ff; 
      --brand-ink: #1e40af;
    "
  >
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 bg-white p-4 z-50 shadow-xl rounded-lg">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-20">
          <div class="flex items-center gap-2">
            <div class="p-2 bg-(--brand) rounded-lg">
              <UIcon name="i-lucide-wrench" class="text-white size-6" />
            </div>
            <span class="text-xl font-bold tracking-tight text-slate-900">{{ businessName }}</span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex space-x-8">
            <a 
              v-for="link in navLinks" 
              :key="link.name" 
              :href="link.href" 
              class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors"
            >
              {{ link.name }}
            </a>
          </nav>

          <div class="hidden md:block">
            <UButton 
              :to="`tel:${b?.phone}`"
              icon="i-lucide-phone"
              size="lg"
              class="bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-sm"
            >
              Call (504) 688-4013
            </UButton>
          </div>

          <!-- Mobile Menu Toggle -->
          <button 
            @click="toggleMenu"
            class="md:hidden p-2 text-slate-600"
            :aria-expanded="isMenuOpen"
            aria-controls="mobile-menu"
          >
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Menu -->
      <transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 px-4 pt-2 pb-6 space-y-2">
          <a 
            v-for="link in navLinks" 
            :key="link.name" 
            :href="link.href" 
            @click="closeMenu"
            class="block px-3 py-4 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md"
          >
            {{ link.name }}
          </a>
          <div class="pt-4">
            <UButton 
              block
              :to="`tel:${b?.phone}`"
              icon="i-lucide-phone"
              size="xl"
              class="bg-(--brand) hover:bg-(--brand-dark)"
            >
              Call Now
            </UButton>
          </div>
        </div>
      </transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-32 lg:pb-40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-16 items-center">
            <div class="lg:col-span-7">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-50 text-(--brand-ink) text-sm font-semibold mb-6">
                <UIcon name="i-lucide-check-circle" class="size-4" />
                Trusted {{ category }} in {{ city }}
              </div>
              <h1 class="text-5xl lg:text-7xl font-extrabold tracking-tight text-slate-900 mb-6 text-balance">
                Professional Plumbing Done Right.
              </h1>
              <p class="text-xl text-slate-600 mb-10 text-pretty max-w-2xl leading-relaxed">
                Expert repairs, emergency service, and quality workmanship. From drain cleaning to tankless water heaters, Martinez Brothers brings decades of technical expertise to every New Orleans home.
              </p>
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton 
                  size="xl" 
                  :to="`tel:${b?.phone}`"
                  class="bg-(--brand) hover:bg-(--brand-dark) px-8 py-4 text-lg font-bold shadow-lg shadow-blue-500/20"
                >
                  Call Now: (504) 688-4013
                </UButton>
                <UButton 
                  size="xl" 
                  variant="outline" 
                  href="#contact"
                  class="border-slate-200 text-slate-700 hover:bg-slate-50 px-8 py-4 text-lg font-bold"
                >
                  Get an Estimate
                </UButton>
              </div>
              
              <!-- Review Badge -->
              <div v-if="b?.review_rating" class="mt-12 flex items-center gap-4">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-sm text-slate-500">
                  <strong class="text-slate-900">{{ b.review_rating }}</strong> / 5.0 Rating 
                  <span class="mx-1">•</span> 
                  {{ b.review_count }} Reviews
                </span>
              </div>
            </div>
            
            <div class="mt-16 lg:mt-0 lg:col-span-5 relative">
              <div class="aspect-[4/5] rounded-2xl overflow-hidden shadow-2xl rotate-2 hover:rotate-0 transition-transform duration-500 border-8 border-white bg-slate-100">
                <img 
                  v-if="b?.thumbnail || b?.images?.[0]?.image"
                  :src="b.images?.[0]?.image || b.thumbnail" 
                  :alt="`${businessName} service area`"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e) => (e.target as HTMLImageElement).style.display = 'none'"
                >
                <div v-else class="w-full h-full bg-gradient-to-br from-blue-500 to-blue-700 flex items-center justify-center p-12 text-white">
                   <UIcon name="i-lucide-wrench" class="size-32 opacity-20" />
                </div>
              </div>
              <!-- Floating Card -->
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-xl shadow-xl border border-slate-100 hidden sm:block">
                <div class="flex items-center gap-3">
                  <div class="size-10 bg-green-500 rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="text-white size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-500 uppercase font-bold tracking-wider">Fast Response</div>
                    <div class="text-sm font-bold text-slate-900">Same-Day Available</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats Bar -->
      <section class="bg-slate-50 py-12 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900">4.9/5</div>
              <div class="text-sm text-slate-500 font-medium mt-1">Customer Rating</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900">{{ b.review_count }}+</div>
              <div class="text-sm text-slate-500 font-medium mt-1">Happy Clients</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900">{{ city }}</div>
              <div class="text-sm text-slate-500 font-medium mt-1">Service Area</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900">100%</div>
              <div class="text-sm text-slate-500 font-medium mt-1">Reliability</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row gap-16 items-center">
            <div class="flex-1 space-y-8">
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 leading-tight">
                A Family-Owned Legacy of <br class="hidden sm:block">Plumbing Excellence.
              </h2>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  At <strong>{{ businessName }}</strong>, we understand that plumbing issues don't just affect your pipes—they affect your daily life. Whether it's a tricky leak detection job in a crawl space or a full tankless water heater upgrade, our team brings a problem-solving mindset to every project.
                </p>
                <p>
                  Our leads, <strong>Nathaniel and Barry</strong>, are frequently highlighted by customers for their honest assessments, transparent pricing, and meticulous attention to detail. We pride ourselves on finding practical solutions that save our clients time and money.
                </p>
              </div>
              <ul class="grid sm:grid-cols-2 gap-4">
                <li v-for="item in ['Licensed & Insured', 'Honest & Practical Advice', 'Clean Professional Work', 'Family Owned & Operated']" :key="item" class="flex items-center gap-3 font-medium text-slate-700">
                  <UIcon name="i-lucide-check" class="text-green-500 size-5" />
                  {{ item }}
                </li>
              </ul>
            </div>
            <div class="flex-1 w-full">
              <div class="grid grid-cols-2 gap-4">
                <div v-for="(img, idx) in safeArr(b?.images).slice(1, 3)" :key="idx" class="rounded-xl overflow-hidden aspect-square bg-slate-100 shadow-lg">
                  <img :src="img.image" :alt="img.title" class="w-full h-full object-cover" referrerpolicy="no-referrer">
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-20">
            <h2 class="text-4xl font-bold mb-6">Our Core Services</h2>
            <p class="text-xl text-slate-400">
              Comprehensive plumbing solutions tailored to the unique infrastructure of New Orleans homes and businesses.
            </p>
          </div>
          
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="svc in services" 
              :key="svc.title"
              class="p-8 rounded-2xl bg-slate-800 border border-slate-700 hover:border-(--brand) transition-all group"
            >
              <div class="size-14 rounded-xl bg-(--brand)/10 flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon :name="svc.icon" class="size-7 text-(--brand) group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold mb-4">{{ svc.title }}</h3>
              <p class="text-slate-400 leading-relaxed">{{ svc.desc }}</p>
            </div>
          </div>
          
          <div class="mt-16 text-center">
            <p class="text-slate-400 mb-8">Need a specific plumbing service not listed?</p>
            <UButton 
              size="xl" 
              variant="link" 
              :to="`tel:${b?.phone}`"
              class="text-white hover:text-(--brand) text-xl font-bold p-0"
            >
              Call us for a quick consultation →
            </UButton>
          </div>
        </div>
      </section>

      <!-- Review Section -->
      <section id="reviews" class="py-24 bg-white scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row justify-between items-end gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-4xl font-bold text-slate-900 mb-6">Verified Customer Success</h2>
              <p class="text-xl text-slate-600">Don't just take our word for it. Here is what New Orleans homeowners are saying about Nathaniel, Barry, and the crew.</p>
            </div>
            <div class="bg-slate-50 px-6 py-4 rounded-2xl border border-slate-100 flex items-center gap-6">
              <div class="text-center">
                <div class="text-3xl font-bold text-slate-900">{{ b.review_rating }}</div>
                <div class="text-xs font-bold text-slate-400 uppercase tracking-widest mt-1">Rating</div>
              </div>
              <div class="w-px h-10 bg-slate-200"></div>
              <div class="text-center">
                <div class="text-3xl font-bold text-slate-900">{{ b.review_count }}</div>
                <div class="text-xs font-bold text-slate-400 uppercase tracking-widest mt-1">Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in safeArr(b?.user_reviews).slice(0, 6)" 
              :key="review.review_id"
              class="bg-white p-8 rounded-2xl border border-slate-100 shadow-sm hover:shadow-md transition-shadow relative"
            >
              <div class="flex gap-1 text-amber-400 mb-6">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <blockquote class="text-slate-700 leading-relaxed mb-8 italic">
                "{{ (review.text_original || review.Description || '').length > 280 ? (review.text_original || review.Description || '').substring(0, 280) + '...' : (review.text_original || review.Description || '') }}"
              </blockquote>
              <div class="flex items-center gap-4 border-t border-slate-50 pt-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="md"
                  class="bg-slate-100"
                />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="text-xs text-slate-500">{{ review.When || 'Verified Customer' }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid CTA -->
      <section class="bg-(--brand) py-20 relative overflow-hidden">
        <div class="absolute inset-0 opacity-10">
          <UIcon name="i-lucide-wrench" class="absolute -top-10 -right-10 size-64 rotate-12" />
          <UIcon name="i-lucide-droplets" class="absolute -bottom-10 -left-10 size-64 -rotate-12" />
        </div>
        <div class="max-w-7xl mx-auto px-4 text-center relative z-10">
          <h2 class="text-3xl sm:text-5xl font-black text-white mb-8 text-balance">
            Stop the Leak. Clear the Clog. <br class="hidden sm:block"> Call Martinez Brothers.
          </h2>
          <div class="flex flex-col sm:flex-row justify-center gap-6">
            <UButton 
              size="xl" 
              :to="`tel:${b?.phone}`"
              class="bg-white text-(--brand-ink) hover:bg-slate-100 px-10 py-5 text-xl font-black rounded-xl shadow-xl"
            >
              Call (504) 688-4013
            </UButton>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div class="space-y-12">
              <div>
                <h2 class="text-4xl font-bold text-slate-900 mb-8">Where to Find Us</h2>
                <div class="space-y-6">
                  <div class="flex gap-4">
                    <div class="size-12 rounded-xl bg-white shadow-sm flex items-center justify-center shrink-0 border border-slate-100">
                      <UIcon name="i-lucide-map-pin" class="text-(--brand) size-6" />
                    </div>
                    <div>
                      <div class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Our Base</div>
                      <address class="text-xl text-slate-700 not-italic font-medium leading-relaxed">
                        {{ b.address }}
                      </address>
                      <UButton 
                        variant="link" 
                        :href="googleMapsUrl"
                        target="_blank"
                        class="p-0 text-(--brand) font-bold mt-2"
                        icon="i-lucide-external-link"
                      >
                        Get Directions
                      </UButton>
                    </div>
                  </div>
                  
                  <div class="flex gap-4">
                    <div class="size-12 rounded-xl bg-white shadow-sm flex items-center justify-center shrink-0 border border-slate-100">
                      <UIcon name="i-lucide-phone" class="text-(--brand) size-6" />
                    </div>
                    <div>
                      <div class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Direct Line</div>
                      <div class="text-xl text-slate-900 font-bold tracking-tight">
                        {{ b.phone }}
                      </div>
                    </div>
                  </div>
                </div>
              </div>

              <div class="bg-white p-8 rounded-2xl border border-slate-100 shadow-sm">
                <h3 class="text-xl font-bold mb-6 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="text-(--brand)" />
                  Opening Hours
                </h3>
                <div class="space-y-3">
                  <div v-for="day in ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']" :key="day" 
                    class="flex justify-between items-center py-2 border-b border-slate-50 last:border-0"
                    :class="{ 'text-(--brand-ink) font-bold': isMounted && today === day }"
                  >
                    <span>{{ day }}</span>
                    <span v-if="day === 'Saturday' || day === 'Sunday'" class="text-slate-400 font-medium">By Appointment</span>
                    <span v-else class="text-slate-600 font-medium">8:00 AM - 5:00 PM</span>
                  </div>
                </div>
                <p class="mt-6 text-sm text-slate-400 italic">Note: Emergency services available 24/7 for urgent plumbing crises.</p>
              </div>
            </div>

            <div class="h-[500px] lg:h-full min-h-[400px] rounded-2xl overflow-hidden shadow-inner border border-slate-200 bg-slate-200 relative">
              <!-- Simplified Google Maps Embed (No API Key Fallback) -->
              <iframe
                v-if="b?.latitude"
                width="100%"
                height="100%"
                style="border:0"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps?q=${b.latitude},${b.longitude || b.longtitude}&z=15&output=embed`"
              ></iframe>
              <div v-else class="w-full h-full flex flex-col items-center justify-center text-slate-400">
                <UIcon name="i-lucide-map" class="size-16 mb-4" />
                <span>Map data unavailable</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-bold text-slate-900 mb-4">Frequently Asked Questions</h2>
            <p class="text-slate-500">Fast answers to common plumbing inquiries.</p>
          </div>
          
          <div class="space-y-4">
            <UAccordion 
              :items="[
                { label: 'Do you offer emergency plumbing service?', content: 'Yes, we prioritize urgent plumbing emergencies like burst pipes, major leaks, and severe drain clogs in the New Orleans area.' },
                { label: 'How much do you charge for a service call?', content: 'We believe in fair and transparent pricing. We offer clear estimates before starting any work so you know exactly what to expect.' },
                { label: 'Are your plumbers licensed and certified?', content: 'Absolutely. Nathaniel is a certified plumbing professional with years of experience handling both residential and commercial systems.' },
                { label: 'Can you install tankless water heaters?', content: 'Yes! We specialize in switching homes to high-efficiency tankless water heater systems for steady hot water and energy savings.' },
                { label: 'What service areas do you cover?', content: 'We primarily serve New Orleans and the surrounding Little Woods area, ensuring prompt response times for our local community.' }
              ]" 
              class="border border-slate-100 rounded-xl overflow-hidden"
              multiple
            />
          </div>
        </div>
      </section>

      <!-- Contact Form Section -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-3xl shadow-xl overflow-hidden border border-slate-100">
            <div class="lg:grid lg:grid-cols-2">
              <div class="p-8 lg:p-16 bg-slate-900 text-white">
                <h2 class="text-4xl font-extrabold mb-8">Ready to get your <br>plumbing fixed?</h2>
                <p class="text-xl text-slate-400 mb-12 leading-relaxed">
                  Fill out the form to request a quote or ask a question. For emergency service, please call us directly for the fastest response.
                </p>
                
                <div class="space-y-8">
                  <div class="flex items-center gap-6">
                    <div class="size-12 rounded-full bg-slate-800 flex items-center justify-center border border-slate-700">
                      <UIcon name="i-lucide-check-circle" class="text-(--brand) size-6" />
                    </div>
                    <span class="text-lg font-medium">Free, Honest Estimates</span>
                  </div>
                  <div class="flex items-center gap-6">
                    <div class="size-12 rounded-full bg-slate-800 flex items-center justify-center border border-slate-700">
                      <UIcon name="i-lucide-check-circle" class="text-(--brand) size-6" />
                    </div>
                    <span class="text-lg font-medium">Certified Technicians</span>
                  </div>
                  <div class="flex items-center gap-6">
                    <div class="size-12 rounded-full bg-slate-800 flex items-center justify-center border border-slate-700">
                      <UIcon name="i-lucide-check-circle" class="text-(--brand) size-6" />
                    </div>
                    <span class="text-lg font-medium">Prompt Scheduling</span>
                  </div>
                </div>
              </div>

              <div class="p-8 lg:p-16">
                <div v-if="formStatus === 'success'" class="h-full flex flex-col items-center justify-center text-center space-y-4">
                  <div class="size-20 bg-green-100 rounded-full flex items-center justify-center mb-4">
                    <UIcon name="i-lucide-check" class="text-green-600 size-10" />
                  </div>
                  <h3 class="text-2xl font-bold text-slate-900">Email Ready to Send!</h3>
                  <p class="text-slate-600 max-w-sm">
                    Your email application should have opened. If it didn't, please send your enquiry directly to 
                    <a href="mailto:martinezplumbingnola@gmail.com" class="text-(--brand) font-bold">martinezplumbingnola@gmail.com</a>.
                  </p>
                  <UButton variant="ghost" @click="formStatus = 'idle'" class="mt-8">Send another message</UButton>
                </div>

                <form v-else @submit.prevent="handleSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off">
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                      <input 
                        id="name"
                        v-model="form.name"
                        type="text" 
                        required
                        maxlength="100"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-blue-100 outline-hidden transition-all"
                        placeholder="John Doe"
                        autocomplete="name"
                      >
                      <p v-if="formErrors.name" class="text-xs text-red-500">{{ formErrors.name }}</p>
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                      <input 
                        id="email"
                        v-model="form.email"
                        type="email" 
                        required
                        maxlength="254"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-blue-100 outline-hidden transition-all"
                        placeholder="john@example.com"
                        autocomplete="email"
                      >
                      <p v-if="formErrors.email" class="text-xs text-red-500">{{ formErrors.email }}</p>
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      id="phone"
                      v-model="form.phone"
                      type="tel" 
                      maxlength="30"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-blue-100 outline-hidden transition-all"
                      placeholder="(504) 000-0000"
                      autocomplete="tel"
                    >
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">How can we help? *</label>
                    <textarea 
                      id="message"
                      v-model="form.message"
                      required
                      maxlength="2000"
                      rows="5"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-blue-100 outline-hidden transition-all resize-none"
                      placeholder="Tell us about your plumbing problem..."
                    ></textarea>
                    <p v-if="formErrors.message" class="text-xs text-red-500">{{ formErrors.message }}</p>
                  </div>

                  <div class="pt-4 space-y-4">
                    <UButton 
                      type="submit" 
                      block 
                      size="xl" 
                      class="bg-(--brand) hover:bg-(--brand-dark) py-4 font-black shadow-lg shadow-blue-500/10"
                      :loading="formStatus === 'sending'"
                    >
                      Prepare Email Enquiry
                    </UButton>
                    <p class="text-xs text-slate-400 text-center">
                      * This form will open your email application to send the message.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-2 space-y-6">
            <div class="flex items-center gap-2 text-white">
              <UIcon name="i-lucide-wrench" class="size-6" />
              <span class="text-2xl font-bold tracking-tight">{{ businessName }}</span>
            </div>
            <p class="text-lg max-w-sm">
              Your professional plumbing solution in New Orleans. Licensed, reliable, and committed to getting the job done right the first time.
            </p>
          </div>
          
          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.name">
                <a :href="link.href" class="hover:text-white transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>
          
          <div>
            <h4 class="text-white font-bold mb-6">Contact Info</h4>
            <ul class="space-y-4">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-slate-500" />
                <span>{{ b.address }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-slate-500" />
                <span class="text-white font-bold">{{ b.phone }}</span>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="border-t border-slate-800 pt-10 flex flex-col md:flex-row justify-between items-center gap-6 text-sm">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-8">
            <a :href="googleMapsUrl" target="_blank" class="hover:text-white transition-colors">Write a Review</a>
            <a href="#location" class="hover:text-white transition-colors">Find Us</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-100 px-4 py-3 pb-[calc(12px+env(safe-area-inset-bottom))] flex gap-3 shadow-[0_-10px_30px_-10px_rgba(0,0,0,0.1)]">
      <UButton 
        block 
        size="xl" 
        class="grow bg-(--brand) hover:bg-(--brand-dark) shadow-blue-500/20" 
        :to="`tel:${b?.phone}`"
        icon="i-lucide-phone"
      >
        Call Now
      </UButton>
      <UButton 
        size="xl" 
        variant="soft" 
        class="bg-slate-50 text-slate-900 border border-slate-200" 
        :href="googleMapsUrl"
        target="_blank"
        icon="i-lucide-map"
      >
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Custom Layout & Variable Support */
:root {
  --brand: #2563eb;
  --brand-dark: #1d4ed8;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

/* Ensure smooth anchor jumps account for header */
.scroll-smooth {
  scroll-behavior: smooth;
}

/* Hide broken images gracefully */
img[display="none"] {
  display: none !important;
}

/* Respect reduced motion */
@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>
