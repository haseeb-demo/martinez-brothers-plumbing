<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { 
  definePageMeta, 
  useFetch, 
  useSeoMeta, 
  useHead, 
  useSchemaOrg, 
  defineLocalBusiness, 
  defineWebPage, 
  defineWebSite,
  defineOgImage
} from '#imports'

/**
 * BRAND CONFIGURATION
 * Industry: Plumbing & Home Services
 * Vibe: Professional, Reliable, Local Experts
 */
definePageMeta({
  colorMode: 'light'
})

// Core Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single Source of Truth with normalization
const b = computed(() => {
  const data = live.value || {}
  return {
    ...data,
    title: data.title || 'Martinez Brothers Plumbing',
    category: data.category || 'Plumber',
    city: data.complete_address?.city || 'New Orleans',
    state: data.complete_address?.state || 'Louisiana',
    phone: data.phone || '(504) 688-4013',
    rating: data.review_rating || 4.9,
    reviews: Array.isArray(data.user_reviews) ? data.user_reviews : [],
    images: Array.isArray(data.images) ? data.images : []
  }
})

// Utility Helpers
const cleanString = (val: unknown) => typeof val === 'string' ? val.trim() : ''
const formatId = (str: string) => str.toLowerCase().replace(/\s+/g, '-')

// SEO & Metadata
const seoTitle = computed(() => `${b.value.title} | Expert Plumbing in ${b.value.city}`)
const seoDesc = computed(() => `Trust ${b.value.title} for reliable plumbing repairs, drain cleaning, and water heater services in ${b.value.city}. 4.9-star rated local experts.`)

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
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

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Structured Data
useSchemaOrg([
  defineWebSite({ name: b.value.title }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'HomeAndConstructionBusiness',
    name: b.value.title,
    image: b.value.thumbnail || b.value.images?.[0]?.image,
    telephone: b.value.phone,
    priceRange: '$$',
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.address,
      addressLocality: b.value.city,
      addressRegion: b.value.state,
      postalCode: b.value.complete_address?.postal_code,
      addressCountry: 'US'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude || b.value.longtitude
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: b.value.rating,
      reviewCount: b.value.review_count || 68
    }
  })
])

// Mobile Menu State
const isMenuOpen = ref(false)
const toggleMenu = () => isMenuOpen.value = !isMenuOpen.value

// Contact Form State
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleContact = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'N/A'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailtoUrl = `mailto:${b.value.phone ? 'martinezbrothersplumbing@example.com' : ''}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// Client-side hydration data
const isMounted = ref(false)
const currentDay = ref('')
onMounted(() => {
  isMounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDay.value = days[new Date().getDay()]
})

// Dynamic Business Highlights
const highlights = computed(() => {
  const items = []
  if (b.value.rating) items.push({ label: 'Rating', value: `${b.value.rating} / 5.0`, icon: 'i-lucide-star' })
  if (b.value.review_count) items.push({ label: 'Reviews', value: `${b.value.review_count} Happy Clients`, icon: 'i-lucide-users' })
  items.push({ label: 'Service', value: 'On-Site Repairs', icon: 'i-lucide-wrench' })
  items.push({ label: 'Location', value: b.value.city, icon: 'i-lucide-map-pin' })
  return items
})

const services = [
  {
    title: 'Emergency Drain Cleaning',
    desc: 'Rapid response for stubborn clogs in sinks, toilets, and main lines. We use advanced diagnostic tools to find and clear obstructions fast.',
    icon: 'i-lucide-droplets'
  },
  {
    title: 'Slab Leak Detection',
    desc: 'Expert rerouting and repair for complex leaks under foundations. Our team focuses on practical, long-term fixes that prevent future damage.',
    icon: 'i-lucide-search'
  },
  {
    title: 'Tankless Water Heaters',
    desc: 'Energy-efficient hot water solutions tailored for your home. We specialize in tankless conversions for consistent, on-demand performance.',
    icon: 'i-lucide-flame'
  },
  {
    title: 'Remodel & Fixture Install',
    desc: 'Clean, professional plumbing for kitchen and bathroom renovations. From custom showers to utility tub installations.',
    icon: 'i-lucide-bath'
  }
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-blue-100 font-sans" :style="{
    '--brand': '#0f4c81',
    '--brand-dark': '#0a355c',
    '--brand-soft': '#eff6ff',
    '--brand-ink': '#1e3a8a'
  }">
    <!-- Accessibility: Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-100 bg-white p-4 shadow-lg rounded-md outline-blue-600">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 h-20 flex items-center justify-between">
        <a href="#" class="flex flex-col">
          <span class="text-xl font-bold tracking-tight text-(--brand-ink)">Martinez Brothers</span>
          <span class="text-xs uppercase tracking-widest text-slate-500 font-semibold">Plumbing Services</span>
        </a>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#services" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#about" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">About Us</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Location</a>
          <UButton 
            v-if="b.phone" 
            :to="`tel:${b.phone}`" 
            color="primary" 
            class="bg-(--brand) hover:bg-(--brand-dark)"
            size="lg"
          >
            Call {{ b.phone }}
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="toggleMenu"
          class="md:hidden p-2 text-slate-600"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="translate-x-full"
        enter-to-class="translate-x-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="translate-x-0"
        leave-to-class="translate-x-full"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="fixed inset-0 z-50 bg-white p-6 md:hidden">
          <div class="flex justify-between items-center mb-10">
            <span class="font-bold text-lg text-(--brand-ink)">Menu</span>
            <button @click="toggleMenu" class="p-2"><UIcon name="i-lucide-x" class="size-8" /></button>
          </div>
          <div class="flex flex-col gap-6 text-2xl font-semibold">
            <a href="#services" @click="toggleMenu">Services</a>
            <a href="#about" @click="toggleMenu">About Us</a>
            <a href="#reviews" @click="toggleMenu">Reviews</a>
            <a href="#contact" @click="toggleMenu">Contact</a>
            <hr class="border-slate-100" />
            <a v-if="b.phone" :href="`tel:${b.phone}`" class="text-(--brand-ink)">Call Now</a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative py-16 lg:py-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 text-center lg:text-left">
            <UBadge variant="subtle" class="mb-4 bg-(--brand-soft) text-(--brand-ink) font-bold px-3 py-1">
              Top Rated in New Orleans
            </UBadge>
            <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 leading-tight mb-6 text-balance">
              Reliable Plumbing Services for Every Need
            </h1>
            <p class="text-lg md:text-xl text-slate-600 mb-8 max-w-xl mx-auto lg:mx-0 text-pretty">
              Expert repairs, drain cleaning, and specialized troubleshooting from your local Martinez Brothers. Serving {{ b.city }} with fast response times and professional workmanship.
            </p>
            <div class="flex flex-col sm:flex-row justify-center lg:justify-start gap-4">
              <UButton 
                v-if="b.phone" 
                :to="`tel:${b.phone}`" 
                size="xl" 
                class="bg-(--brand) hover:bg-(--brand-dark) px-8 shadow-lg shadow-blue-900/20"
              >
                Call for Emergency Repair
              </UButton>
              <UButton 
                to="#contact" 
                size="xl" 
                variant="outline" 
                class="border-slate-200 hover:bg-slate-50 px-8"
              >
                Get an Estimate
              </UButton>
            </div>
            
            <div class="mt-10 flex items-center justify-center lg:justify-start gap-4">
              <div class="flex -space-x-2">
                <UAvatar v-for="i in 4" :key="i" src="https://images.unsplash.com/photo-1599566150163-29194dcaad36?auto=format&fit=crop&w=64&h=64" class="ring-2 ring-white" />
              </div>
              <div class="text-sm">
                <div class="flex items-center gap-1 text-amber-500 font-bold">
                  <UIcon name="i-lucide-star" class="size-4 fill-current" />
                  <span>{{ b.rating }} / 5.0</span>
                </div>
                <p class="text-slate-500">Trusted by 68+ neighbors</p>
              </div>
            </div>
          </div>

          <div class="relative">
            <div class="aspect-square sm:aspect-4/3 rounded-2xl overflow-hidden shadow-2xl relative">
              <img 
                :src="b.thumbnail || 'https://images.unsplash.com/photo-1584622650111-993a426fbf0a?auto=format&fit=crop&w=800&q=80'" 
                alt="Plumbing maintenance and repair"
                class="w-full h-full object-cover"
                loading="eager"
                fetchpriority="high"
                referrerpolicy="no-referrer"
                @error="(e) => (e.target as HTMLImageElement).src = 'https://images.unsplash.com/photo-1607472586893-edb57bdc0e39?auto=format&fit=crop&w=800&q=80'"
              />
              <div class="absolute inset-0 bg-linear-to-t from-black/40 via-transparent to-transparent"></div>
              <div class="absolute bottom-6 left-6 right-6 p-4 bg-white/90 backdrop-blur-md rounded-xl border border-white/50">
                <p class="text-sm font-bold text-(--brand-ink)">Latest Service in New Orleans</p>
                <p class="text-xs text-slate-600">Tankless water heater conversion completed in Little Woods.</p>
              </div>
            </div>
            <!-- Decorative Elements -->
            <div class="absolute -top-6 -right-6 size-24 bg-(--brand-soft) rounded-full -z-10"></div>
            <div class="absolute -bottom-10 -left-10 size-40 bg-slate-100 rounded-full -z-10"></div>
          </div>
        </div>
      </section>

      <!-- Highlights Grid -->
      <section class="py-12 bg-slate-50 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div v-for="item in highlights" :key="item.label" class="text-center group">
              <div class="inline-flex items-center justify-center size-12 rounded-xl bg-white shadow-sm mb-4 group-hover:scale-110 transition-transform">
                <UIcon :name="item.icon" class="size-6 text-(--brand-ink)" />
              </div>
              <p class="text-xs font-bold uppercase tracking-widest text-slate-400 mb-1">{{ item.label }}</p>
              <p class="text-lg font-bold text-slate-800">{{ item.value }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold mb-6">Expert Solutions for Your Home & Business</h2>
            <p class="text-slate-600 text-lg">
              Whether it's a minor faucet fix or a complex underground slab leak, our team brings years of specialized troubleshooting experience to every job in the Greater New Orleans area.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="s in services" :key="s.title" class="p-8 rounded-2xl bg-white border border-slate-100 hover:border-blue-100 hover:shadow-xl transition-all group">
              <div class="size-14 rounded-2xl bg-(--brand-soft) flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon :name="s.icon" class="size-7 text-(--brand-ink) group-hover:text-white transition-colors" />
              </div>
              <h3 class="text-xl font-bold mb-3">{{ s.title }}</h3>
              <p class="text-slate-600 text-sm leading-relaxed">{{ s.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-slate-50 scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4 pt-12">
                  <img src="https://images.unsplash.com/photo-1504328345606-18bbc8c9d7d1?auto=format&fit=crop&w=400" class="rounded-2xl shadow-lg" alt="Professional tools" />
                  <img src="https://images.unsplash.com/photo-1541271696563-3be2f99a7b28?auto=format&fit=crop&w=400" class="rounded-2xl shadow-lg" alt="Plumbing install" />
                </div>
                <div class="space-y-4">
                  <img src="https://images.unsplash.com/photo-1521207418485-99c705420785?auto=format&fit=crop&w=400" class="rounded-2xl shadow-lg" alt="Leak detection" />
                  <img src="https://images.unsplash.com/photo-1581094794329-c8112a89af12?auto=format&fit=crop&w=400" class="rounded-2xl shadow-lg" alt="Water lines" />
                </div>
              </div>
            </div>

            <div>
              <h2 class="text-3xl font-bold mb-6">Honest, Local, & Skilled Workmanship</h2>
              <div class="space-y-6 text-slate-600 text-lg">
                <p>
                  At Martinez Brothers Plumbing, we pride ourselves on being more than just repairmen. We are troubleshooters who look for the smartest, most cost-effective path to fixing your plumbing problems without unnecessary property damage.
                </p>
                <p>
                  Specializing in both residential and commercial services, we tackle everything from standard drain cleaning to complex slab leak rerouting. Our customers frequently mention Nathaniel and Barry's attention to detail and clear communication.
                </p>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mt-8">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-6 text-green-600 shrink-0" />
                    <div>
                      <p class="font-bold text-slate-900">Same-Day Service</p>
                      <p class="text-sm">Available for urgent repairs on short notice.</p>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-6 text-green-600 shrink-0" />
                    <div>
                      <p class="font-bold text-slate-900">Fair Pricing</p>
                      <p class="text-sm">Clear estimates with no surprise hidden charges.</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row justify-between items-end gap-6 mb-12">
            <div>
              <h2 class="text-3xl font-bold mb-4">What Our Clients Say</h2>
              <p class="text-slate-600">Join over 60+ families in New Orleans who trust our plumbing expertise.</p>
            </div>
            <div class="bg-(--brand-soft) p-4 rounded-xl border border-blue-100">
              <div class="flex items-center gap-2 mb-1">
                <div class="flex text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="font-bold text-lg">{{ b.rating }}</span>
              </div>
              <p class="text-xs font-bold text-slate-500 uppercase tracking-tighter">Google Verified Rating</p>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" class="p-8 rounded-2xl bg-white border border-slate-100 flex flex-col h-full shadow-sm hover:shadow-md transition-shadow">
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-400">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-4', i <= review.Rating ? 'fill-current' : 'opacity-20']" />
              </div>
              <blockquote class="text-sm text-slate-600 leading-relaxed italic line-clamp-6 mb-4">
                "{{ review.text_original || review.Description }}"
              </blockquote>
              <div class="mt-auto">
                <span class="text-xs font-medium text-(--brand-ink) bg-(--brand-soft) px-2 py-1 rounded">Verified Customer</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact & Location Section -->
      <section id="contact" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-5 gap-12">
            <!-- Form Column -->
            <div class="lg:col-span-3 bg-white p-8 md:p-12 rounded-3xl shadow-xl border border-slate-100">
              <h2 class="text-3xl font-bold mb-4">Send us an Enquiry</h2>
              <p class="text-slate-600 mb-8">Need a quote or have a tricky plumbing problem? Fill out the form below and it will open your email app with your message ready to send.</p>
              
              <form @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden">
                  <label for="website">Website</label>
                  <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label class="text-sm font-bold text-slate-700" for="name">Your Name *</label>
                    <input id="name" v-model="form.name" required type="text" placeholder="John Doe" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-blue-100 outline-hidden transition-all" />
                  </div>
                  <div class="space-y-2">
                    <label class="text-sm font-bold text-slate-700" for="email">Email Address *</label>
                    <input id="email" v-model="form.email" required type="email" placeholder="john@example.com" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-blue-100 outline-hidden transition-all" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label class="text-sm font-bold text-slate-700" for="phone">Phone Number</label>
                  <input id="phone" v-model="form.phone" type="tel" placeholder="(504) 000-0000" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-blue-100 outline-hidden transition-all" />
                </div>

                <div class="space-y-2">
                  <label class="text-sm font-bold text-slate-700" for="message">How can we help? *</label>
                  <textarea id="message" v-model="form.message" required rows="4" placeholder="Tell us about the issue..." class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-blue-100 outline-hidden transition-all"></textarea>
                </div>

                <UButton 
                  type="submit" 
                  size="xl" 
                  block
                  :loading="formStatus === 'sending'"
                  class="bg-(--brand) hover:bg-(--brand-dark) py-4 rounded-xl text-lg font-bold"
                >
                  Prepare My Email Enquiry
                </UButton>

                <p class="text-center text-xs text-slate-400">
                  By clicking, your email application will open. You will need to click 'Send' in your app.
                </p>

                <div v-if="formStatus === 'success'" class="p-4 bg-green-50 border border-green-200 text-green-700 rounded-xl text-center" aria-live="polite">
                  <p class="font-bold mb-1">Your email app should have opened!</p>
                  <p class="text-sm">If it didn't, please email us directly at <strong>martinezbrothersplumbing@example.com</strong></p>
                </div>
              </form>
            </div>

            <!-- Info Column -->
            <div class="lg:col-span-2 flex flex-col gap-8">
              <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100">
                <h3 class="text-xl font-bold mb-6">Contact Information</h3>
                <div class="space-y-6">
                  <a v-if="b.phone" :href="`tel:${b.phone}`" class="flex items-start gap-4 group">
                    <div class="size-10 bg-(--brand-soft) rounded-full flex items-center justify-center shrink-0 group-hover:bg-(--brand) transition-colors">
                      <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) group-hover:text-white" />
                    </div>
                    <div>
                      <p class="text-xs font-bold uppercase tracking-widest text-slate-400">Call Us</p>
                      <p class="text-lg font-bold group-hover:text-(--brand-ink)">{{ b.phone }}</p>
                    </div>
                  </a>
                  <div class="flex items-start gap-4">
                    <div class="size-10 bg-(--brand-soft) rounded-full flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink)" />
                    </div>
                    <div>
                      <p class="text-xs font-bold uppercase tracking-widest text-slate-400">Main Office</p>
                      <p class="text-lg font-bold">{{ b.address }}</p>
                      <p class="text-sm text-slate-500">Serving all New Orleans neighborhoods.</p>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Map Embed -->
              <div class="bg-white p-2 rounded-3xl shadow-sm border border-slate-100 overflow-hidden grow min-h-[300px]">
                <iframe
                  width="100%"
                  height="100%"
                  class="rounded-2xl"
                  frameborder="0" style="border:0"
                  :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(b.address)}&center=${b.latitude},${b.longitude}`"
                  allowfullscreen
                  loading="lazy"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="space-y-6">
            <a href="#" class="flex flex-col">
              <span class="text-2xl font-bold tracking-tight">Martinez Brothers</span>
              <span class="text-xs uppercase tracking-widest text-blue-400 font-semibold">Plumbing Experts</span>
            </a>
            <p class="text-slate-400 text-pretty">
              Premium plumbing services in New Orleans. Honest advice, fair pricing, and skilled troubleshooting for your home or business.
            </p>
            <div class="flex gap-4">
              <UButton variant="ghost" class="text-white hover:bg-white/10" square aria-label="Facebook"><UIcon name="i-lucide-facebook" class="size-6" /></UButton>
              <UButton variant="ghost" class="text-white hover:bg-white/10" square aria-label="Instagram"><UIcon name="i-lucide-instagram" class="size-6" /></UButton>
            </div>
          </div>

          <div>
            <h4 class="font-bold text-lg mb-6">Quick Links</h4>
            <ul class="space-y-4 text-slate-400">
              <li><a href="#services" class="hover:text-white transition-colors">Our Services</a></li>
              <li><a href="#about" class="hover:text-white transition-colors">About the Company</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Testimonials</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Us</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-lg mb-6">Core Services</h4>
            <ul class="space-y-4 text-slate-400">
              <li>Drain Cleaning</li>
              <li>Slab Leak Repair</li>
              <li>Water Heater Install</li>
              <li>Pipe Repair & Replace</li>
              <li>Kitchen & Bath Remodels</li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-lg mb-6">Local Presence</h4>
            <p class="text-slate-400 mb-4">{{ b.address }}</p>
            <p class="text-slate-400 mb-4">Phone: {{ b.phone }}</p>
            <UBadge v-if="isMounted && currentDay" color="blue" variant="subtle" class="bg-blue-900/50 text-blue-300">
              Open & Serving New Orleans today
            </UBadge>
          </div>
        </div>

        <div class="pt-10 border-t border-slate-800 text-center text-sm text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved. Professionally serving Louisiana.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-6 left-6 right-6 z-40">
      <div class="bg-(--brand) shadow-2xl rounded-2xl flex items-center p-2 border border-blue-400/30">
        <a 
          v-if="b.phone" 
          :href="`tel:${b.phone}`" 
          class="grow flex items-center justify-center gap-3 py-3 text-white font-bold"
        >
          <UIcon name="i-lucide-phone-call" class="size-5" />
          Call Now
        </a>
        <div class="w-px h-8 bg-blue-400/30"></div>
        <a 
          href="#contact" 
          class="grow flex items-center justify-center gap-3 py-3 text-white font-bold"
        >
          <UIcon name="i-lucide-message-square" class="size-5" />
          Enquire
        </a>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Colors for Tailwind v4 compatibility */
:root {
  --brand: #0f4c81;
  --brand-dark: #0a355c;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
}

@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in-up {
  animation: fade-in-up 0.6s ease-out forwards;
}

/* Ensure no horizontal scroll */
body {
  overflow-x: hidden;
}

/* Custom Scrollbar for desktop */
@media (min-width: 1024px) {
  ::-webkit-scrollbar {
    width: 8px;
  }
  ::-webkit-scrollbar-track {
    background: #f1f5f9;
  }
  ::-webkit-scrollbar-thumb {
    background: #cbd5e1;
    border-radius: 10px;
  }
  ::-webkit-scrollbar-thumb:hover {
    background: #94a3b8;
  }
}
</style>
</template> or </style>.
</template>
