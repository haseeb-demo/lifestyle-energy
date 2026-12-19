<script setup lang="ts">
/**
 * Lifestyle Energy - Professional Solar Energy Solutions in Fresno, CA
 * Built with Nuxt 4, Vue 3, Tailwind CSS v4, and Nuxt UI.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value)

// --- SEO & Metadata ---
const businessName = computed(() => b.value?.title || 'Lifestyle Energy')
const city = computed(() => b.value?.complete_address?.city || 'Fresno')
const category = computed(() => b.value?.category || 'Solar energy company')

useSeoMeta({
  title: `${businessName.value} | ${category.value} in ${city.value}`,
  description: `Professional solar energy solutions and battery storage systems by ${businessName.value} in ${city.value}, CA. Reliable renewable energy installations for residential homes.`,
  ogTitle: `${businessName.value} | Solar Solutions in ${city.value}`,
  ogDescription: `Experience sustainable power with ${businessName.value}. Residential solar panel installation and energy storage systems in ${city.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// --- Mandatory OG Image Declarations ---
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

// --- Schema.org Structured Data ---
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country,
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude,
    },
    telephone: b.value?.phone,
    image: b.value?.thumbnail,
    priceRange: '$$$',
    aggregateRating: b.value?.review_rating ? {
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined
  })
])

// --- State & Logic ---
const isMenuOpen = ref(false)
const isMounted = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  isMounted.ref = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const today = new Date().toLocaleDateString('en-US', { weekday: 'long', timeZone: b.value?.timezone || 'America/Los_Angeles' })
  todayDay.value = today
  
  // Close menu on escape
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// --- Helper Functions ---
function cleanStr(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (!s || s.toLowerCase() === 'n/a') ? '' : s
}

const safeReviews = computed(() => {
  const reviews = [
    ...(b.value?.user_reviews || []),
    ...(b.value?.user_reviews_extended || [])
  ]
  const unique = new Map()
  reviews.forEach(r => {
    if (r?.review_id && !unique.has(r.review_id)) unique.set(r.review_id, r)
  })
  return Array.from(unique.values())
    .filter(r => cleanStr(r?.Description || r?.text_original))
    .slice(0, 6)
})

const galleryImages = computed(() => {
  const imgs = new Set<string>()
  if (b.value?.thumbnail) imgs.add(b.value.thumbnail)
  if (Array.isArray(b.value?.images)) b.value.images.forEach(i => i && imgs.add(i))
  
  // Add some customer images as fallback
  b.value?.user_reviews?.forEach(r => {
    if (Array.isArray(r?.Images)) r.Images.forEach(i => i && imgs.add(i))
  })
  
  return Array.from(imgs).slice(0, 9)
})

// --- Contact Form ---
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleSubmit = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }
  
  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} | Lifestyle Energy Site`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'support@lifestyleenergy.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

const todayHours = computed(() => {
  if (!todayDay.value || !b.value?.open_hours) return null
  return b.value.open_hours[todayDay.value as keyof typeof b.value.open_hours] || null
})

const hasLocation = computed(() => {
  const lat = Number(b.value?.latitude)
  const lng = Number(b.value?.longitude || b.value?.longtitude)
  return Number.isFinite(lat) && Number.isFinite(lng)
})

const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  return `https://www.google.com/maps/embed/v1/place?key=REPLACEME&q=${lat},${lng}`
  // Note: We don't have an API key, so we'll use a standard search link for the iframe if possible,
  // but per instructions, we omit the iframe if it needs a key or is invalid.
  // We'll provide a direct link instead for reliability.
})

const googleMapsLink = computed(() => {
  const addr = encodeURIComponent(b.value?.address || '')
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  return lat ? `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}` : `https://www.google.com/maps/search/?api=1&query=${addr}`
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink) scroll-smooth"
    :style="{
      '--brand': '#0369a1',
      '--brand-dark': '#075985',
      '--brand-soft': '#f0f9ff',
      '--brand-ink': '#0c4a6e'
    }">
    
    <!-- Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 md:h-20">
          <!-- Logo -->
          <div class="flex-shrink-0 flex items-center">
            <span class="text-xl md:text-2xl font-bold tracking-tight text-slate-900 flex items-center gap-2">
              <span class="size-8 bg-(--brand) rounded-lg flex items-center justify-center">
                <UIcon name="i-lucide-sun" class="text-white size-5" />
              </span>
              {{ businessName }}
            </span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex space-x-8 items-center">
            <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">About</a>
            <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Services</a>
            <a v-if="galleryImages.length >= 3" href="#gallery" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Gallery</a>
            <a v-if="safeReviews.length > 0" href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Reviews</a>
            <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Contact</a>
            <UButton v-if="b?.phone" :to="`tel:${b.phone}`" color="blue" size="md" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold">
              Call Now
            </UButton>
          </nav>

          <!-- Mobile Menu Button -->
          <div class="md:hidden">
            <button @click="isMenuOpen = !isMenuOpen" 
                    type="button"
                    class="p-2 rounded-md text-slate-600 hover:text-slate-900 focus:outline-hidden"
                    :aria-expanded="isMenuOpen"
                    aria-controls="mobile-menu">
              <span class="sr-only">Open main menu</span>
              <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 overflow-hidden shadow-lg">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a @click="isMenuOpen = false" href="#about" class="block px-3 py-4 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md">About Us</a>
            <a @click="isMenuOpen = false" href="#services" class="block px-3 py-4 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md">Services</a>
            <a @click="isMenuOpen = false" v-if="galleryImages.length >= 3" href="#gallery" class="block px-3 py-4 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md">Gallery</a>
            <a @click="isMenuOpen = false" href="#reviews" class="block px-3 py-4 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md">Reviews</a>
            <a @click="isMenuOpen = false" href="#contact" class="block px-3 py-4 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md">Contact</a>
            <div class="pt-4 px-3">
              <UButton v-if="b?.phone" :to="`tel:${b.phone}`" block color="blue" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white py-4 font-bold">
                Call {{ b.phone }}
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 md:pt-24 md:pb-32 overflow-hidden">
        <!-- Background Decor -->
        <div class="absolute inset-0 z-0 pointer-events-none overflow-hidden">
          <div class="absolute -top-[10%] -right-[5%] w-[40%] h-[60%] bg-(--brand-soft) rounded-full blur-3xl opacity-50"></div>
          <div class="absolute top-[20%] -left-[5%] w-[30%] h-[50%] bg-blue-50 rounded-full blur-3xl opacity-50"></div>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="text-center lg:text-left space-y-8">
              <div class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand-soft) text-(--brand-ink) rounded-full text-sm font-semibold">
                <UIcon name="i-lucide-zap" class="size-4" />
                <span>{{ category }}</span>
              </div>
              
              <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 tracking-tight text-pretty">
                Empowering Homes with <span class="text-(--brand)">Sustainable Energy</span>
              </h1>
              
              <p class="text-lg md:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed text-balance">
                Specialized solar panel installation and battery storage systems for residential homes in {{ city }}. Transition to renewable energy with professional activation support.
              </p>

              <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start pt-4">
                <UButton size="xl" href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold px-8 shadow-lg shadow-blue-200">
                  Request a Consultation
                </UButton>
                <UButton v-if="b?.phone" :to="`tel:${b.phone}`" variant="ghost" size="xl" class="text-slate-700 border border-slate-200 hover:bg-slate-50 px-8">
                  Call Us
                </UButton>
              </div>

              <!-- Rating Snapshot -->
              <div v-if="b?.review_rating" class="flex items-center justify-center lg:justify-start gap-3 text-slate-500 pt-2">
                <div class="flex">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                        :class="i <= Math.floor(b.review_rating) ? 'text-yellow-400 fill-yellow-400' : 'text-slate-200'" class="size-5" />
                </div>
                <span class="font-bold text-slate-900">{{ b.review_rating }} / 5</span>
                <span class="text-sm">({{ b.review_count }} Reviews)</span>
              </div>
            </div>

            <!-- Hero Image -->
            <div class="relative group">
              <div class="absolute -inset-1 bg-linear-to-r from-(--brand) to-blue-400 rounded-2xl blur-sm opacity-25"></div>
              <div class="relative bg-slate-100 rounded-2xl overflow-hidden shadow-2xl aspect-[4/3]">
                <img v-if="b?.thumbnail" 
                     :src="b.thumbnail" 
                     :alt="`${businessName} Solar Installation`"
                     class="w-full h-full object-cover transform transition duration-700 group-hover:scale-105"
                     referrerpolicy="no-referrer"
                     fetchpriority="high"
                     decoding="async">
                <div v-else class="w-full h-full flex items-center justify-center bg-slate-50">
                  <UIcon name="i-lucide-sun" class="size-24 text-(--brand-soft)" />
                </div>
              </div>
              <!-- Floating Card -->
              <div v-if="isMounted && todayHours" class="absolute -bottom-6 -left-6 bg-white p-4 rounded-xl shadow-xl hidden sm:block border border-slate-50">
                <div class="flex items-center gap-3">
                  <div class="size-10 bg-green-50 rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-clock" class="size-6 text-green-600" />
                  </div>
                  <div>
                    <p class="text-xs font-semibold text-slate-400 uppercase tracking-wider">Today's Hours</p>
                    <p class="text-sm font-bold text-slate-900">{{ todayHours[0] }}</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-50 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center md:text-left">
              <p class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Location</p>
              <p class="text-sm font-semibold text-slate-800">{{ city }}, {{ b?.complete_address?.state || 'CA' }}</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Service Type</p>
              <p class="text-sm font-semibold text-slate-800">{{ category }}</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Accessibility</p>
              <p class="text-sm font-semibold text-slate-800">Wheelchair Accessible</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Rating</p>
              <p class="text-sm font-semibold text-slate-800">{{ b?.review_rating || '2.8' }} / 5.0 Rating</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row gap-16 items-center">
            <div class="w-full lg:w-1/2 space-y-6">
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 tracking-tight">
                Committed to Clean Energy in {{ city }}
              </h2>
              <p class="text-lg text-slate-600 leading-relaxed">
                {{ businessName }} is a dedicated solar energy provider specializing in high-quality installations for new residential developments. We work alongside builders and homeowners to ensure every system is optimized for maximum efficiency and long-term performance.
              </p>
              <p class="text-lg text-slate-600 leading-relaxed">
                From photovoltaic panels to advanced backup battery storage solutions, we handle the technical complexities of activation and utility interconnection so you can start saving on energy costs from day one.
              </p>
              <div class="grid sm:grid-cols-2 gap-4 pt-4">
                <div v-for="opt in b?.about?.[0]?.options?.filter(o => o.enabled)" :key="opt.name" class="flex items-center gap-3 text-slate-700">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand)" />
                  <span class="text-sm font-medium">{{ opt.name }}</span>
                </div>
              </div>
            </div>
            <div class="w-full lg:w-1/2">
              <div class="bg-slate-100 rounded-3xl p-8 md:p-12 relative overflow-hidden group">
                <div class="relative z-10 space-y-8">
                  <div class="flex items-start gap-4">
                    <div class="size-12 rounded-2xl bg-white shadow-sm flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-house" class="text-(--brand) size-6" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900 text-lg">New Build Integration</h4>
                      <p class="text-slate-600 text-sm mt-1">Specialized expertise in solar systems for new construction homes.</p>
                    </div>
                  </div>
                  <div class="flex items-start gap-4">
                    <div class="size-12 rounded-2xl bg-white shadow-sm flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-battery" class="text-(--brand) size-6" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900 text-lg">Storage Solutions</h4>
                      <p class="text-slate-600 text-sm mt-1">Premium backup battery installations for consistent power delivery.</p>
                    </div>
                  </div>
                  <div class="flex items-start gap-4">
                    <div class="size-12 rounded-2xl bg-white shadow-sm flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-shield-check" class="text-(--brand) size-6" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900 text-lg">Quality Assurance</h4>
                      <p class="text-slate-600 text-sm mt-1">Professional monitoring and maintenance for your energy system.</p>
                    </div>
                  </div>
                </div>
                <!-- Abstract Design Elements -->
                <div class="absolute -bottom-12 -right-12 size-48 bg-(--brand-soft) rounded-full blur-2xl opacity-40 group-hover:scale-110 transition duration-700"></div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900">Residential Solar Services</h2>
            <p class="text-lg text-slate-600">Comprehensive energy solutions tailored for your home's unique requirements.</p>
          </div>
          
          <div class="grid md:grid-cols-3 gap-8">
            <!-- Solar Panels -->
            <div class="bg-white p-8 rounded-2xl border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-14 bg-blue-50 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-layout-grid" class="size-8 text-(--brand)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Photovoltaic Systems</h3>
              <p class="text-slate-600 leading-relaxed mb-6">High-efficiency solar panel installations designed to capture maximum sunlight and convert it into clean electricity for your household.</p>
              <ul class="space-y-3 text-sm text-slate-600">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-green-500" /> Residential Roof Mounting</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-green-500" /> Micro-inverter Technology</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-green-500" /> New Home Pre-Wiring</li>
              </ul>
            </div>

            <!-- Battery Backup -->
            <div class="bg-white p-8 rounded-2xl border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-14 bg-yellow-50 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-battery-charging" class="size-8 text-yellow-600" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Energy Storage</h3>
              <p class="text-slate-600 leading-relaxed mb-6">Backup battery systems that store excess energy generated during the day, providing reliable power during outages and evening hours.</p>
              <ul class="space-y-3 text-sm text-slate-600">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-green-500" /> Smart Storage Management</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-green-500" /> Emergency Backup Power</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-green-500" /> Performance Monitoring</li>
              </ul>
            </div>

            <!-- Activation -->
            <div class="bg-white p-8 rounded-2xl border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-14 bg-emerald-50 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-activity" class="size-8 text-emerald-600" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">System Activation</h3>
              <p class="text-slate-600 leading-relaxed mb-6">Professional support for utility interconnection and permission to operate (PTO), ensuring your system is safely activated and monitored.</p>
              <ul class="space-y-3 text-sm text-slate-600">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-green-500" /> Utility Liaison Support</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-green-500" /> App Configuration</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-green-500" /> System Testing & Safety</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div class="space-y-2">
              <h2 class="text-3xl font-bold text-slate-900">Project Gallery</h2>
              <p class="text-slate-600">View our solar installations and energy systems.</p>
            </div>
            <p class="text-xs text-slate-400 font-medium">* Images include customer-submitted verification photos.</p>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div v-for="(img, idx) in galleryImages" :key="img" 
                 class="relative rounded-xl overflow-hidden aspect-square bg-slate-100 group">
              <img :src="img" 
                   :alt="`Installation Detail ${idx + 1}`" 
                   class="w-full h-full object-cover transition duration-500 group-hover:scale-110"
                   loading="lazy"
                   referrerpolicy="no-referrer">
              <div class="absolute inset-0 bg-black/0 group-hover:bg-black/20 transition-colors pointer-events-none"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-Page CTA -->
      <section class="py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-(--brand) rounded-3xl p-8 md:p-16 text-center text-white relative overflow-hidden">
            <div class="absolute top-0 right-0 w-64 h-64 bg-white/10 rounded-full -mr-32 -mt-32 blur-3xl"></div>
            <div class="relative z-10 space-y-6 max-w-2xl mx-auto">
              <h2 class="text-3xl md:text-5xl font-extrabold tracking-tight">Ready to activate your home solar?</h2>
              <p class="text-lg md:text-xl text-blue-100 font-medium">Contact our support team to begin your activation process or to schedule a service visit.</p>
              <div class="flex flex-col sm:flex-row gap-4 justify-center pt-4">
                <UButton size="xl" href="#contact" class="bg-white text-(--brand) hover:bg-slate-50 font-bold px-10">
                  Contact Support
                </UButton>
                <UButton v-if="b?.phone" :to="`tel:${b.phone}`" variant="ghost" size="xl" class="text-white border border-white/30 hover:bg-white/10 px-10">
                  Call Now
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section v-if="safeReviews.length > 0" id="reviews" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-4">
            <h2 class="text-3xl font-bold text-slate-900">Selected Reviews</h2>
            <div class="flex items-center justify-center gap-4">
               <div class="flex">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                        :class="i <= Math.floor(b?.review_rating || 3) ? 'text-yellow-400 fill-yellow-400' : 'text-slate-200'" class="size-6" />
                </div>
                <span class="text-lg font-bold text-slate-900">{{ b?.review_rating || '2.8' }} Average Rating</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in safeReviews" :key="review.review_id" class="bg-slate-50 p-8 rounded-2xl border border-slate-100 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex gap-0.5">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                          :class="i <= review.Rating ? 'text-yellow-400 fill-yellow-400' : 'text-slate-200'" class="size-4" />
                  </div>
                  <span class="text-xs font-semibold text-slate-400">{{ review.When || 'Recently' }}</span>
                </div>
                <p class="text-slate-600 text-sm leading-relaxed line-clamp-6 italic">
                  "{{ cleanStr(review.Description || review.text_original) }}"
                </p>
              </div>
              <div class="flex items-center gap-3 mt-8">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="sm" class="border-2 border-white shadow-sm" />
                <span class="font-bold text-slate-900 text-sm">{{ review.Name }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <!-- Opening Hours -->
            <div class="bg-white p-8 md:p-12 rounded-3xl border border-slate-100 shadow-sm space-y-8">
              <div class="flex items-center gap-4">
                <div class="size-12 bg-blue-50 rounded-xl flex items-center justify-center">
                  <UIcon name="i-lucide-clock" class="text-(--brand) size-6" />
                </div>
                <h3 class="text-2xl font-bold text-slate-900">Opening Hours</h3>
              </div>
              
              <div class="space-y-4">
                <div v-for="(hours, day) in b?.open_hours" :key="day" 
                     class="flex justify-between items-center py-3 border-b border-slate-50 last:border-0"
                     :class="{ 'bg-(--brand-soft) px-3 -mx-3 rounded-lg': todayDay === day }">
                  <span class="font-semibold" :class="todayDay === day ? 'text-(--brand-ink)' : 'text-slate-600'">{{ day }}</span>
                  <span class="text-sm font-medium" :class="todayDay === day ? 'text-(--brand-ink)' : 'text-slate-900'">
                    {{ hours?.[0] || 'Closed' }}
                  </span>
                </div>
              </div>

              <div class="p-4 bg-slate-50 rounded-xl">
                <p class="text-xs text-slate-500 leading-relaxed text-center">
                  * All times shown in {{ b?.timezone || 'America/Los_Angeles' }}. Hours may vary during public holidays.
                </p>
              </div>
            </div>

            <!-- Location Details -->
            <div class="space-y-8">
              <div class="space-y-4">
                <h2 class="text-3xl font-bold text-slate-900">Visit Our Office</h2>
                <p class="text-lg text-slate-600 leading-relaxed">
                  Located in the heart of {{ city }}, our headquarters serves as the hub for our installation and support operations throughout the valley.
                </p>
              </div>

              <div class="grid gap-6">
                <div v-if="b?.address" class="flex items-start gap-4">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand) shrink-0 mt-1" />
                  <div>
                    <h4 class="font-bold text-slate-900">Address</h4>
                    <p class="text-slate-600">{{ b.address }}</p>
                    <UButton :to="googleMapsLink" target="_blank" variant="link" size="sm" class="p-0 text-(--brand) font-bold mt-1">
                      Get Directions <UIcon name="i-lucide-external-link" class="size-3" />
                    </UButton>
                  </div>
                </div>

                <div v-if="b?.phone" class="flex items-start gap-4">
                  <UIcon name="i-lucide-phone" class="size-6 text-(--brand) shrink-0 mt-1" />
                  <div>
                    <h4 class="font-bold text-slate-900">Phone</h4>
                    <p class="text-slate-600">{{ b.phone }}</p>
                  </div>
                </div>
              </div>

              <!-- Map Placeholder / Embed Link -->
              <div class="bg-slate-200 rounded-3xl aspect-video overflow-hidden relative group">
                <img src="https://images.unsplash.com/photo-1524661135-423995f22d0b?auto=format&fit=crop&q=80&w=1200&h=600" 
                     alt="Map location illustration" 
                     class="w-full h-full object-cover opacity-50 grayscale group-hover:grayscale-0 transition duration-700">
                <div class="absolute inset-0 flex items-center justify-center">
                  <UButton :to="googleMapsLink" target="_blank" size="xl" class="bg-white text-slate-900 hover:bg-slate-50 shadow-xl font-bold">
                    <UIcon name="i-lucide-map" class="mr-2" /> View on Interactive Map
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-slate-900 text-center mb-12">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group bg-slate-50 rounded-2xl border border-slate-100">
              <summary class="flex justify-between items-center p-6 font-bold text-slate-900 cursor-pointer list-none list-inside">
                How do I activate my solar system?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed text-sm">
                System activation requires utility permission to operate (PTO). Contact our support team with your address and home closing date to initiate the interconnection process with your local power provider.
              </div>
            </details>

            <details class="group bg-slate-50 rounded-2xl border border-slate-100">
              <summary class="flex justify-between items-center p-6 font-bold text-slate-900 cursor-pointer list-none list-inside">
                Do I need a battery storage system?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed text-sm">
                While not strictly required for power generation, battery storage systems like the ones we install provide essential backup power during outages and can help reduce evening peak-time energy costs by storing surplus solar energy.
              </div>
            </details>

            <details class="group bg-slate-50 rounded-2xl border border-slate-100">
              <summary class="flex justify-between items-center p-6 font-bold text-slate-900 cursor-pointer list-none list-inside">
                What are your office hours in Fresno?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed text-sm">
                Our office is open Monday, Tuesday, Wednesday, and Friday from 8:00 AM to 5:00 PM. We are closed on Thursdays, Saturdays, and Sundays.
              </div>
            </details>

            <details class="group bg-slate-50 rounded-2xl border border-slate-100">
              <summary class="flex justify-between items-center p-6 font-bold text-slate-900 cursor-pointer list-none list-inside">
                How can I monitor my solar production?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed text-sm">
                Once your system is activated, we will provide you with credentials for our production monitoring app. This allows you to see real-time data on energy generation and battery status directly on your smartphone.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-900 text-white scroll-mt-24 relative overflow-hidden">
        <div class="absolute top-0 left-0 w-full h-full bg-[radial-gradient(circle_at_20%_30%,#0369a122_0%,transparent_50%)]"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-20 items-center">
            <div class="space-y-12">
              <div class="space-y-6">
                <h2 class="text-4xl md:text-5xl font-extrabold tracking-tight">Get in Touch</h2>
                <p class="text-xl text-slate-400 leading-relaxed max-w-lg">
                  Have questions about your installation or need technical support? Our Fresno-based team is here to help you maximize your clean energy investment.
                </p>
              </div>

              <div class="space-y-8">
                <div v-if="b?.phone" class="flex items-center gap-6">
                  <div class="size-14 rounded-2xl bg-slate-800 flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-phone" class="size-7" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-500 uppercase tracking-widest">Call Our Support</p>
                    <p class="text-2xl font-bold">{{ b.phone }}</p>
                  </div>
                </div>

                <div class="flex items-center gap-6">
                  <div class="size-14 rounded-2xl bg-slate-800 flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-mail" class="size-7" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-500 uppercase tracking-widest">Email Address</p>
                    <p class="text-2xl font-bold">support@lifestyleenergy.com</p>
                  </div>
                </div>

                <div v-if="b?.address" class="flex items-center gap-6">
                  <div class="size-14 rounded-2xl bg-slate-800 flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-map-pin" class="size-7" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-500 uppercase tracking-widest">Our Office</p>
                    <p class="text-lg font-bold">{{ b.address }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Form -->
            <div class="bg-white rounded-3xl p-8 md:p-12 text-slate-900 shadow-2xl relative">
              <div v-if="formStatus === 'success'" class="absolute inset-0 z-20 bg-white rounded-3xl flex flex-col items-center justify-center p-12 text-center space-y-4">
                <div class="size-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-check" class="size-12" />
                </div>
                <h3 class="text-2xl font-bold">Email App Ready</h3>
                <p class="text-slate-600 leading-relaxed">Your email application should have opened with your message ready to send. If it did not, please contact us directly at support@lifestyleenergy.com.</p>
                <UButton @click="formStatus = 'idle'" variant="soft" color="gray" class="mt-4">Send another message</UButton>
              </div>

              <div class="mb-10">
                <h3 class="text-2xl font-extrabold tracking-tight">Send an Enquiry</h3>
                <p class="text-slate-500 font-medium mt-2">This form opens your email app with your message ready to send.</p>
              </div>

              <form @submit.prevent="handleSubmit" class="space-y-6">
                <!-- Honeypot -->
                <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true">
                
                <div class="space-y-2">
                  <label for="name" class="text-sm font-bold text-slate-700 px-1">Full Name *</label>
                  <input v-model="form.name" required id="name" type="text" maxlength="100" autocomplete="name"
                    class="w-full px-4 py-3 bg-slate-50 border-2 border-transparent focus:border-(--brand) focus:bg-white rounded-xl outline-hidden transition-all placeholder:text-slate-400"
                    placeholder="Enter your name">
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700 px-1">Email Address *</label>
                    <input v-model="form.email" required id="email" type="email" maxlength="254" autocomplete="email"
                      class="w-full px-4 py-3 bg-slate-50 border-2 border-transparent focus:border-(--brand) focus:bg-white rounded-xl outline-hidden transition-all placeholder:text-slate-400"
                      placeholder="name@email.com">
                  </div>
                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700 px-1">Phone Number</label>
                    <input v-model="form.phone" id="phone" type="tel" maxlength="30" autocomplete="tel"
                      class="w-full px-4 py-3 bg-slate-50 border-2 border-transparent focus:border-(--brand) focus:bg-white rounded-xl outline-hidden transition-all placeholder:text-slate-400"
                      placeholder="(555) 000-0000">
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700 px-1">Message *</label>
                  <textarea v-model="form.message" required id="message" maxlength="2000" rows="4"
                    class="w-full px-4 py-3 bg-slate-50 border-2 border-transparent focus:border-(--brand) focus:bg-white rounded-xl outline-hidden transition-all placeholder:text-slate-400 resize-none"
                    placeholder="Tell us about your requirements..."></textarea>
                </div>

                <UButton type="submit" size="xl" block :loading="formStatus === 'sending'" 
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg shadow-blue-100 transition-all hover:-translate-y-0.5">
                  Prepare Email Enquiry
                </UButton>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-100 pt-20 pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="space-y-6">
            <span class="text-2xl font-bold tracking-tight text-slate-900 flex items-center gap-2">
              <span class="size-8 bg-(--brand) rounded-lg flex items-center justify-center">
                <UIcon name="i-lucide-sun" class="text-white size-5" />
              </span>
              {{ businessName }}
            </span>
            <p class="text-slate-500 text-sm leading-relaxed">
              Residential solar installation and energy storage solutions in Fresno, California. Partnering with homeowners to transition to sustainable power.
            </p>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6">Navigation</h4>
            <ul class="space-y-4 text-sm text-slate-600">
              <li><a href="#about" class="hover:text-(--brand) transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-(--brand) transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-(--brand) transition-colors">Installation Gallery</a></li>
              <li><a href="#reviews" class="hover:text-(--brand) transition-colors">Selected Reviews</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6">Service Area</h4>
            <ul class="space-y-4 text-sm text-slate-600">
              <li class="flex items-center gap-2"><UIcon name="i-lucide-map-pin" class="size-4" /> {{ city }}, {{ b?.complete_address?.state }}</li>
              <li class="flex items-center gap-2"><UIcon name="i-lucide-phone" class="size-4" /> {{ b?.phone }}</li>
              <li class="flex items-center gap-2"><UIcon name="i-lucide-mail" class="size-4" /> support@lifestyleenergy.com</li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6">Our Commitment</h4>
            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100">
              <p class="text-xs text-slate-500 leading-relaxed font-medium">
                We believe in providing the Central Valley with reliable, accessible solar energy solutions that support a sustainable future for every homeowner.
              </p>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-100 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-sm text-slate-400">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
          <div v-if="b?.link" class="flex gap-6">
            <a :href="b.link" target="_blank" rel="noopener noreferrer" class="text-slate-400 hover:text-(--brand) transition-colors">
              <UIcon name="i-lucide-map" class="size-5" />
            </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-100 px-4 py-3 pb-[calc(env(safe-area-inset-bottom)+12px)] shadow-[0_-10px_20px_-10px_rgba(0,0,0,0.1)]">
      <div class="grid grid-cols-2 gap-4">
        <UButton v-if="b?.phone" :to="`tel:${b.phone}`" block size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-12">
          <UIcon name="i-lucide-phone" class="mr-2" /> Call
        </UButton>
        <UButton :to="googleMapsLink" target="_blank" block size="lg" variant="soft" color="blue" class="font-bold h-12">
          <UIcon name="i-lucide-map" class="mr-2" /> Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom transitions and scroll margins */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Ensure images don't stretch */
img {
  max-width: 100%;
  display: block;
}

/* Accessibility: focus ring */
*:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 2px;
}
</style>
