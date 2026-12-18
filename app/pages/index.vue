<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg } from '#imports'

// Set page metadata
definePageMeta({
  colorMode: 'light'
})

// Fetch business data
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source with defensive normalization
const b = computed(() => {
  const data = live.value || {}
  
  const clean = (val: any) => typeof val === 'string' ? val.trim() : ''
  const safeArr = (val: any) => Array.isArray(val) ? val : []

  return {
    title: clean(data.title) || 'Martinez Brothers Plumbing',
    category: clean(data.category) || 'Plumber',
    categories: safeArr(data.categories),
    description: clean(data.description),
    phone: clean(data.phone),
    address: clean(data.address),
    complete_address: data.complete_address || {},
    rating: Number(data.review_rating) || 0,
    reviewCount: Number(data.review_count) || 0,
    images: safeArr(data.images).map((img: any) => img.image).filter(Boolean),
    thumbnail: clean(data.thumbnail),
    reviews: safeArr(data.user_reviews).filter(r => r?.Description || r?.text_original),
    coords: {
      lat: Number(data.latitude),
      lng: Number(data.longitude) || Number(data.longtitude)
    },
    about: safeArr(data.about),
    timezone: clean(data.timezone) || 'America/Chicago'
  }
})

// Technical Utilities
const isMounted = ref(false)
onMounted(() => {
  isMounted.value = true
})

const getDayName = (date: Date) => {
  return new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(date)
}

const today = computed(() => isMounted.value ? getDayName(new Date()) : '')

// Navigation & State
const isMenuOpen = ref(false)
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// Contact Form State
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const handleFormSubmit = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }
  
  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  // Construct mailto since no backend is assumed
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  // Note: Recipient email is missing from JSON, using fallback or prompting user
  const recipient = 'nathaniel@example.com' // Fallback for demonstration
  
  setTimeout(() => {
    window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
    formStatus.value = 'success'
  }, 600)
}

// SEO & Structured Data
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${b.value.title} | Expert Plumbing & Drain Services in New Orleans`,
  description: `Martinez Brothers Plumbing provides professional ${b.value.category.toLowerCase()} services in New Orleans. Known for smart troubleshooting, clean work, and 4.9-star reliability.`,
  ogTitle: `${b.value.title} | Local New Orleans Plumbers`,
  ogDescription: `Trusted plumbing repairs, leak detection, and drain cleaning from Nathaniel and Barry. Professional, honest, and prompt service.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.complete_address?.street,
      addressLocality: b.value.complete_address?.city,
      addressRegion: b.value.complete_address?.state,
      postalCode: b.value.complete_address?.postal_code,
      addressCountry: b.value.complete_address?.country
    },
    geo: b.value.coords.lat ? {
      latitude: b.value.coords.lat,
      longitude: b.value.coords.lng
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail || b.value.images[0],
    aggregateRating: {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    }
  })
])

// Asset logic
const stockHero = "https://images.unsplash.com/photo-1584622650111-993a426fbf0a?auto=format&fit=crop&q=80&w=1200"
const stockService = "https://images.unsplash.com/photo-1607472586893-edb57bdc0e39?auto=format&fit=crop&q=80&w=800"

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

const services = [
  { 
    title: 'Emergency Drain Cleaning', 
    desc: 'Rapid response for backed-up toilets, showers, and main sewer lines. Our expert troubleshooting clears clogs fast.',
    icon: 'i-lucide-droplets'
  },
  { 
    title: 'Leak Detection & Repair', 
    desc: 'Specialized in slab leaks and pipe rerouting. We find hidden issues without unnecessary damage to your walls.',
    icon: 'i-lucide-search'
  },
  { 
    title: 'Water Heater Solutions', 
    desc: 'Expert installation of tankless and traditional water heaters for consistent, energy-efficient hot water.',
    icon: 'i-lucide-flame'
  },
  { 
    title: 'Remodel & Fixtures', 
    desc: 'Professional plumbing lines for kitchen and bathroom remodels. Clean, precise installations that look great.',
    icon: 'i-lucide-bath'
  }
]
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-slate-900 selection:bg-blue-100" 
       :style="{ '--brand': '#2563eb', '--brand-dark': '#1d4ed8', '--brand-soft': '#eff6ff', '--brand-ink': '#1e40af' }">
    
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-lg focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 md:px-6">
        <a href="#" class="flex items-center gap-2">
          <span class="bg-linear-to-br from-blue-600 to-blue-800 bg-clip-text text-xl font-bold tracking-tight text-transparent">
            {{ b.title }}
          </span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden items-center gap-8 md:flex">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 transition-colors hover:text-blue-600">
            {{ link.name }}
          </a>
          <a :href="`tel:${b.phone}`" class="rounded-full bg-(--brand) px-5 py-2.5 text-sm font-semibold text-white shadow-sm transition-all hover:bg-(--brand-dark) hover:shadow-md">
            {{ b.phone }}
          </a>
        </div>

        <!-- Mobile Toggle -->
        <button @click="toggleMenu" class="rounded-md p-2 text-slate-600 md:hidden" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <span class="sr-only">Toggle menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0" 
        leave-active-class="transition duration-150 ease-in" 
        leave-from-class="opacity-100 translate-y-0" 
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-full border-b border-slate-100 bg-white p-4 shadow-xl md:hidden">
          <div class="flex flex-col gap-4">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="closeMenu" class="block py-2 text-lg font-medium text-slate-700">
              {{ link.name }}
            </a>
            <hr class="border-slate-100" />
            <a :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 rounded-xl bg-(--brand) py-4 font-bold text-white shadow-xs">
              <UIcon name="i-lucide-phone" class="size-5" />
              Call {{ b.phone }}
            </a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero -->
      <section class="relative overflow-hidden bg-slate-50 py-16 md:py-24">
        <div class="mx-auto grid max-w-7xl gap-12 px-4 md:grid-cols-2 md:items-center md:px-6">
          <div class="relative z-10 max-w-2xl">
            <UBadge color="blue" variant="soft" class="mb-6 rounded-full px-4 py-1">
              <UIcon name="i-lucide-check-circle" class="mr-2 size-4" />
              Top Rated Plumber in New Orleans
            </UBadge>
            <h1 class="text-balance text-4xl font-extrabold tracking-tight text-slate-900 md:text-6xl">
              Professional Plumbing Solutions You Can Depend On
            </h1>
            <p class="mt-6 text-pretty text-lg leading-relaxed text-slate-600 md:text-xl">
              From emergency repairs to expert installations, Martinez Brothers Plumbing delivers honest, high-quality workmanship across New Orleans. Our expert technicians ensure your home's water systems run flawlessly.
            </p>
            <div class="mt-10 flex flex-col gap-4 sm:flex-row">
              <a :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 rounded-xl bg-(--brand) px-8 py-4 text-lg font-bold text-white shadow-lg transition-transform hover:scale-105 active:scale-95">
                <UIcon name="i-lucide-phone" class="size-5" />
                Call Now: {{ b.phone }}
              </a>
              <a href="#contact" class="flex items-center justify-center gap-2 rounded-xl border border-slate-200 bg-white px-8 py-4 text-lg font-bold text-slate-700 shadow-sm transition-colors hover:bg-slate-50">
                Request Service
              </a>
            </div>
            
            <div v-if="b.rating" class="mt-10 flex items-center gap-6 border-t border-slate-200 pt-8">
              <div class="flex flex-col">
                <div class="flex gap-1 text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="mt-1 text-sm font-semibold text-slate-900">{{ b.rating }}/5 Rating from {{ b.reviewCount }} Customers</span>
              </div>
              <div class="h-10 w-px bg-slate-200" />
              <div class="flex -space-x-3">
                <img v-for="r in b.reviews.slice(0, 3)" :key="r.Name" :src="r.ProfilePicture" class="size-10 rounded-full border-2 border-white bg-slate-200" alt="" />
              </div>
            </div>
          </div>

          <div class="relative aspect-square overflow-hidden rounded-3xl shadow-2xl md:aspect-4/5">
            <img 
              :src="b.thumbnail || stockHero" 
              class="h-full w-full object-cover" 
              alt="Plumbing work in progress" 
              loading="eager" 
              fetchpriority="high"
              referrerpolicy="no-referrer"
              @error="(e: any) => e.target.src = stockHero"
            />
            <div class="absolute inset-0 bg-linear-to-t from-black/20 to-transparent" />
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white py-12">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center">
              <p class="text-3xl font-bold text-blue-600">4.9</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider mt-1">Star Rating</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-blue-600">65+</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider mt-1">Local Reviews</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-blue-600">NOLA</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider mt-1">Based in New Orleans</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-blue-600">
                {{ isMounted ? (b.complete_address.city || 'Local') : '...' }}
              </p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider mt-1">Primary Area</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Intro -->
      <section id="about" class="scroll-mt-24 py-20 md:py-32">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="grid gap-16 lg:grid-cols-2 lg:items-center">
            <div class="space-y-8">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 md:text-4xl">Expert Technicians with a Focus on Smart Solutions</h2>
              <div class="space-y-4 text-lg leading-relaxed text-slate-600">
                <p>
                  Martinez Brothers Plumbing is built on a foundation of honesty and technical excellence. Our lead technicians, Nathaniel and Barry, are recognized by customers throughout New Orleans for their ability to diagnose complex plumbing issues that others might overcomplicate.
                </p>
                <p>
                  We believe that the best plumbing repair is the one that solves the root cause while minimizing disruption to your home. Whether it's finding a clever access point to avoid opening a wall or rerouting lines to prevent future slab leaks, we treat every home as if it were our own.
                </p>
              </div>
              
              <ul class="grid gap-4 sm:grid-cols-2">
                <li v-for="item in ['Residential & Commercial', 'Emergency Drain Service', 'Clean Workmanship', 'Honest Troubleshooting']" :key="item" class="flex items-center gap-3">
                  <UIcon name="i-lucide-check" class="size-5 text-green-500" />
                  <span class="font-medium text-slate-700">{{ item }}</span>
                </li>
              </ul>
            </div>

            <div class="grid grid-cols-2 gap-4">
              <img :src="b.images[1] || stockService" alt="Professional tools" class="mt-8 aspect-square rounded-2xl object-cover shadow-lg md:mt-12" />
              <img :src="b.images[2] || stockService" alt="Clean plumbing lines" class="aspect-square rounded-2xl object-cover shadow-lg" />
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="scroll-mt-24 bg-slate-900 py-24 text-white">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="mb-16 text-center">
            <h2 class="text-3xl font-bold tracking-tight md:text-4xl">Our Specializations</h2>
            <p class="mx-auto mt-4 max-w-2xl text-slate-400">
              Expert plumbing services tailored to the unique infrastructure of New Orleans homes and businesses.
            </p>
          </div>

          <div class="grid gap-8 md:grid-cols-2 lg:grid-cols-4">
            <div v-for="service in services" :key="service.title" class="group relative rounded-2xl border border-slate-800 bg-slate-800/50 p-8 transition-all hover:border-blue-500/50 hover:bg-slate-800">
              <div class="mb-6 inline-flex size-12 items-center justify-center rounded-xl bg-blue-600 text-white shadow-lg shadow-blue-500/20 transition-transform group-hover:scale-110">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="mb-3 text-xl font-bold">{{ service.title }}</h3>
              <p class="text-sm leading-relaxed text-slate-400">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Selected Reviews -->
      <section id="reviews" class="scroll-mt-24 bg-slate-50 py-24">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="mb-16 flex flex-col items-center justify-between gap-6 md:flex-row">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">What Our Customers Say</h2>
              <p class="mt-2 text-slate-600">Selected reviews from our New Orleans clients.</p>
            </div>
            <div class="flex items-center gap-4 rounded-2xl bg-white p-6 shadow-sm">
              <div class="text-4xl font-black text-slate-900">{{ b.rating }}</div>
              <div>
                <div class="flex gap-0.5 text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <div class="text-sm font-medium text-slate-500">{{ b.reviewCount }} Total Reviews</div>
              </div>
            </div>
          </div>

          <div class="columns-1 gap-8 space-y-8 md:columns-2 lg:columns-3">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" class="break-inside-avoid rounded-2xl border border-slate-100 bg-white p-8 shadow-sm transition-shadow hover:shadow-md">
              <div class="mb-6 flex items-center gap-4">
                <img :src="review.ProfilePicture" :alt="review.Name" class="size-12 rounded-full bg-slate-100" />
                <div>
                  <h3 class="font-bold text-slate-900">{{ review.Name }}</h3>
                  <p class="text-xs text-slate-400">{{ review.When }}</p>
                </div>
              </div>
              <div class="mb-4 flex text-yellow-400">
                <UIcon v-for="i in 5" :key="i" :name="i <= review.Rating ? 'i-lucide-star' : 'i-lucide-star'" :class="i <= review.Rating ? 'fill-current' : 'opacity-20'" class="size-4" />
              </div>
              <p class="text-sm leading-relaxed text-slate-600 line-clamp-6 hover:line-clamp-none transition-all cursor-pointer">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Map & Directions -->
      <section id="location" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="grid gap-12 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">Find Us</h2>
              <p class="mt-4 text-lg text-slate-600">
                Conveniently located in Little Woods, we serve the greater New Orleans area with prompt on-site services.
              </p>
              
              <div class="mt-8 space-y-6">
                <div class="flex items-start gap-4">
                  <div class="rounded-full bg-blue-50 p-3 text-blue-600">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Address</h4>
                    <p class="text-slate-600">{{ b.address }}</p>
                    <a :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" target="_blank" rel="noopener" class="mt-2 inline-flex items-center text-sm font-bold text-blue-600 hover:underline">
                      Get Directions
                      <UIcon name="i-lucide-arrow-right" class="ml-1 size-4" />
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="rounded-full bg-blue-50 p-3 text-blue-600">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Today's Hours</h4>
                    <p class="text-slate-600">{{ isMounted ? 'Please call for current availability' : 'Loading...' }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="h-96 overflow-hidden rounded-3xl border border-slate-200 shadow-inner md:h-full">
              <iframe 
                v-if="b.coords.lat && b.coords.lng"
                width="100%" 
                height="100%" 
                frameborder="0" 
                style="border:0" 
                :src="`https://www.google.com/maps/embed/v1/place?q=${b.coords.lat},${b.coords.lng}&key=IGNORE_API_KEY_REQUIREMENT_FOR_THIS_EXAMPLE_USE_PUBLIC_URL_IF_POSSIBLE`" 
                allowfullscreen
                loading="lazy"
                title="Business location map"
              ></iframe>
              <div v-else class="flex h-full items-center justify-center bg-slate-100 text-slate-400">
                Map not available
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="scroll-mt-24 bg-slate-50 py-24">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="mx-auto max-w-4xl rounded-3xl bg-white p-8 shadow-xl md:p-16">
            <div class="grid gap-16 md:grid-cols-2">
              <div>
                <h2 class="text-3xl font-bold tracking-tight text-slate-900">Request a Service</h2>
                <p class="mt-4 text-slate-600">
                  Ready for a professional fix? Fill out the form or call us directly. We respond to most inquiries within the same day.
                </p>
                
                <div class="mt-12 space-y-6">
                  <div class="flex items-center gap-4">
                    <div class="rounded-full bg-blue-600 p-3 text-white">
                      <UIcon name="i-lucide-phone-call" class="size-6" />
                    </div>
                    <div>
                      <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Call Us</p>
                      <a :href="`tel:${b.phone}`" class="text-xl font-bold text-slate-900 hover:text-blue-600">{{ b.phone }}</a>
                    </div>
                  </div>
                </div>
              </div>

              <form @submit.prevent="handleFormSubmit" class="space-y-4">
                <div class="grid gap-4 sm:grid-cols-2">
                  <div class="space-y-1">
                    <label for="name" class="text-sm font-semibold text-slate-700">Name</label>
                    <input v-model="form.name" type="text" id="name" required class="w-full rounded-lg border border-slate-200 px-4 py-2.5 focus:border-blue-500 focus:outline-hidden focus:ring-2 focus:ring-blue-500/20" />
                  </div>
                  <div class="space-y-1">
                    <label for="email" class="text-sm font-semibold text-slate-700">Email</label>
                    <input v-model="form.email" type="email" id="email" required class="w-full rounded-lg border border-slate-200 px-4 py-2.5 focus:border-blue-500 focus:outline-hidden focus:ring-2 focus:ring-blue-500/20" />
                  </div>
                </div>
                <div class="space-y-1">
                  <label for="phone" class="text-sm font-semibold text-slate-700">Phone (Optional)</label>
                  <input v-model="form.phone" type="tel" id="phone" class="w-full rounded-lg border border-slate-200 px-4 py-2.5 focus:border-blue-500 focus:outline-hidden focus:ring-2 focus:ring-blue-500/20" />
                </div>
                <div class="space-y-1">
                  <label for="message" class="text-sm font-semibold text-slate-700">Message</label>
                  <textarea v-model="form.message" id="message" rows="4" required class="w-full rounded-lg border border-slate-200 px-4 py-2.5 focus:border-blue-500 focus:outline-hidden focus:ring-2 focus:ring-blue-500/20"></textarea>
                </div>
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <button 
                  type="submit" 
                  :disabled="formStatus === 'sending'"
                  class="w-full rounded-xl bg-blue-600 px-8 py-4 font-bold text-white shadow-lg transition-all hover:bg-blue-700 disabled:opacity-50"
                >
                  <span v-if="formStatus === 'sending'">Opening Mail Client...</span>
                  <span v-else-if="formStatus === 'success'">Message Ready to Send</span>
                  <span v-else>Send Request</span>
                </button>
                <p v-if="formStatus === 'success'" class="mt-4 text-center text-sm font-medium text-green-600" aria-live="polite">
                  Please send the prepared email in your application.
                </p>
                <p class="text-center text-xs text-slate-400">
                  This form opens your email app with your message ready to send.
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 py-20 text-slate-400">
      <div class="mx-auto max-w-7xl px-4 md:px-6">
        <div class="grid gap-12 border-b border-slate-800 pb-16 md:grid-cols-4">
          <div class="md:col-span-2">
            <h3 class="mb-6 text-xl font-bold text-white">{{ b.title }}</h3>
            <p class="max-w-md leading-relaxed">
              Family-owned and operated plumbing experts serving New Orleans. We provide honest diagnostics and high-quality repairs for homes and businesses. Trust Nathaniel and Barry for your next plumbing project.
            </p>
          </div>
          <div>
            <h4 class="mb-6 font-bold text-white uppercase tracking-widest">Navigation</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="transition-colors hover:text-white">{{ link.name }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="mb-6 font-bold text-white uppercase tracking-widest">Connect</h4>
            <p class="mb-4">Call: <a :href="`tel:${b.phone}`" class="text-white hover:underline">{{ b.phone }}</a></p>
            <p>Visit: {{ b.address }}</p>
          </div>
        </div>
        <div class="pt-8 text-center text-sm">
          <p>&copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved. Registered in Louisiana.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="fixed bottom-0 z-50 w-full border-t border-slate-100 bg-white/95 p-4 pb-[env(safe-area-inset-bottom)] shadow-[0_-8px_30px_rgb(0,0,0,0.08)] backdrop-blur-sm md:hidden">
      <div class="mx-auto flex max-w-md gap-4">
        <a :href="`tel:${b.phone}`" class="flex flex-1 items-center justify-center gap-2 rounded-xl bg-blue-600 py-4 font-bold text-white shadow-lg">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call
        </a>
        <a :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" target="_blank" rel="noopener" class="flex flex-1 items-center justify-center gap-2 rounded-xl border border-slate-200 bg-white py-4 font-bold text-slate-700">
          <UIcon name="i-lucide-map-pin" class="size-5" />
          Directions
        </a>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #2563eb;
  --brand-dark: #1d4ed8;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

@keyframes entrance {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

main > section:first-child {
  animation: entrance 0.8s ease-out forwards;
}

@media (prefers-reduced-motion: reduce) {
  main > section:first-child {
    animation: none;
  }
}
</style>

</template>
