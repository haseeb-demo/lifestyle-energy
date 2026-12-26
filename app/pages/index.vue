<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// --- Helper Functions for Defensive Data Normalization ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

function isValidHttpUrl(string: unknown): boolean {
  if (typeof string !== 'string' || !string) return false
  try {
    const url = new URL(string)
    return url.protocol === 'http:' || url.protocol === 'https:'
  } catch {
    return false
  }
}

// --- Embedded Business Data Fallback ---
const embeddedData = {
  longitude: -119.8741759,
  latitude: 36.8070419,
  longtitude: -119.8741759,
  input_id: "b368d773-9968-4010-ba93-d5f70c6735da",
  link: "https://www.google.com/maps/place/Lifestyle+Energy/data=!4m7!3m6!1s0x80946789cf988213:0x967e4feb4c676952!8m2!3d36.8070419!4d-119.8741759!16s%2Fg%2F11bx4c0q11!19sChIJE4KYz4lnlIARUmlnTOtPfpY?authuser=0&hl=en&g_ep=EgoyMDI2MTIxNi4wIJJjKgBIAVAD&rclk=1",
  cid: "10844192824772487506",
  title: "Lifestyle Energy",
  categories: ["Solar energy company"],
  category: "Solar energy company",
  address: "4525 W Shaw Ave, Fresno, CA 93722",
  open_hours: {
    Friday: ["8 AM–5 PM"],
    Monday: ["8 AM–5 PM"],
    Saturday: ["Closed"],
    Sunday: ["Closed"],
    Thursday: ["Closed"],
    Tuesday: ["8 AM–5 PM"],
    Wednesday: ["8 AM–5 PM"]
  },
  web_site: "",
  phone: "(855) 533-5848",
  plus_code: "R44G+R8 Fresno, California",
  review_count: 24,
  review_rating: 2.8,
  reviews_per_rating: {
    "1": 13,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 11
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AL4_8Wi_j9GrJUUutNtP1x_dnqj-096viZmxErw8DoJFfAOoFRH0Lvynx3ZJ9rqb2bP5yJajAA2QYTMHQ_hv2Ul4--6-u6RE3MT_s-ikYR5mYurIfc64a8ln7AI8PrTI2nkLm8cJxwKbgRAaYY7H=w408-h725-k-no",
  timezone: "America/Los_Angeles",
  place_id: "ChIJE4KYz4lnlIARUmlnTOtPfpY",
  images: [],
  complete_address: {
    borough: "",
    street: "4525 W Shaw Ave",
    city: "Fresno",
    postal_code: "93722",
    state: "California",
    country: "US"
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Melinda Rountree",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocITVu2Ox_mglI6lllwtaZONRdDTIS8rl1fBQ-souczK-3qxg=s120-c-rp-mo-ba12-br100",
      Rating: 1,
      Description: "I had to leave a star otherwise I would not have given them anything! The customer service is awful. You scheduled an apt and the technicians never show up on time or they show up on unscheduled days!...",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AL4_8WgUiBDv2HhX5syEMMH9bOrpv3ncYe0HLKgRZBlwDPWaVt5skV4YuycWoIZS7ybFW2mdQxO3C2d4MomkL4ZQet3V9XxSnJhe0aTpiOra3P-jAChLXmvU0rr809tqpNTD-_-cgaPrREokiGg=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AL4_8WiPPhJ1CS5VJHxnXQIKaD_IbdvmTUBdeSMjQ7AZd772k1Rda9VpYKaY-SuNOsZeP7I_6gCtG8IJP8RTfjWUbC3sIbEGd-PSDeAA3uT9I6hLHoMU2cmRju1ye5-HEHFIcwnTMFquiVrc7lBc=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AL4_8WguI1DDt9dh9dCHBjPF3MnsPFHIMmTOn90JfXokoyAmZdESf788n1seOcTc0gteCiQWHD-eE2mTbt6VGG8o-RnvZa4C4FZnX3FuPuou3td4Zww63X-WA3uU0m_s-NWJ1Xhi5APGQz7ulLk=k-no"
      ],
      When: "3 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2t4YWNqUXhaRFEzYTJGSVpuUlRhVlJDVEZCUVoxRRAB",
      text_original: "I had to leave a star otherwise I would not have given them anything! The customer service is awful. You scheduled an apt and the technicians never show up on time or they show up on unscheduled days! The are messy! I came home to trash all over my yard my garage moved around when I had specific instructions on how and where we wanted our battery installed! They had a soda exploded inside my garage leaving the mess for me to clean, trash and cans all on my roof! They even left the ladder inside my closet and craw space with insulation everywhere, there were scuff marks all over my walls! This is a brand new home and this kind of work is unacceptable!! My back up battery was installed aprox 2 months ago and I had to call for warranty apt because the screws are coming out and no1 ever showed up!! I only did business with this company because it’s who the builders were using! Do your research before making a huge decision this company is awful!!",
      published_at: "2026-08-18T20:41:49.701957Z"
    },
    {
      Name: "Ricky Prasad",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKvRAti36uZ2EjhRtnbu6_YNtubloA5-1ylRSiCY7qCK4CIiQ=s120-c-rp-mo-br100",
      Rating: 1,
      Description: "If I could I would give them a 0/5. I recently purchesed a new build home and I spoke with Bill G when I signed the solar contract back in December...",
      When: "10 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21wVmVXcERZVnBHUkU5cVpXeDVYMFUwTjFGclJHYxAB",
      text_original: "If I could I would give them a 0/5. I recently purchesed a new build home and I spoke with Bill G when I signed the solar contract back in December. Bill told me that everything had been done and all I had to do when I moved in was give the support staff a call and they would start the activation process. When I moved in at the end of December I had utilities transfered over to my name and let them know i contacted my power company. In January I contacted lifestyle and they said that they couldn't find the paperwork and would contact my power company via email...",
      published_at: "2026-02-02T22:03:26.643758Z"
    },
    {
      Name: "Dale Walton",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVOt_iGJlIma_5JgVt-J15XECVeEP1uIbz_7O5TC9MWOybiu3UK=s120-c-rp-mo-br100",
      Rating: 1,
      Description: "So far not impressed at all. Near 0 communication since the beginning of purchasing a new home through San Joaquin homes...",
      When: "2 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUNQMHJmR1JBEAE",
      text_original: "So far not impressed at all. Near 0 communication since the beginning of purchasing a new home through San Joaquin homes. The sales person gave very ambiguous answers and danced around anything that resembled a definitive and solid answer from the beginning...",
      published_at: "2024-11-22T23:31:35.802669Z"
    },
    {
      Name: "S",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKiFQ1YZvz2sE4ouwhCbcqZ38LRyy8k1OKiFf8nZRgckJxGAw=s120-c-rp-mo-ba12-br100",
      Rating: 1,
      Description: "Don't sign a contract with this company through San Joaquin Valley Homes. Their solar is not sized properly to power home...",
      When: "a year ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT214dWVuWmFVREZDUzFwTWVtdEtiVW93VldreVIxRRAB",
      text_original: "Don't sign a contract with this company through San Joaquin Valley Homes. Their solar is not sized properly to power home and likely is wildly overpriced. Cannot even get anyone on the phone to provide support. It seems like the whole company is like one guy who sits on the beach cashing checks from dumb homeowners who get scammed into leasing from them. I can't even get them to give me my account number or to send a bill. Really amateur stuff.",
      reply_text_original: "We are sorry to hear about your difficulties contacting us. Perhaps you are calling the wrong number? For immediate assistance during business hours, please call 559 228 0229 to reach our support team.\nWhile the base solar system that came with your home may not cover 100% of your energy needs if you use a lot of electricity (especially in the evenings while the system is offline), we will be happy to make sure everything is operational and that you are set up with production monitoring access.\nHopefully we are able to address your concerns and improve your experience moving forward!",
      published_at: "2025-08-20T02:01:15.600952Z"
    },
    {
      Name: "maaciass 27",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUmep-JqHxk610GyWkCaZi0z4MCz3LbMqMVstgAn_fJa85V0xE=s120-c-rp-mo-br100",
      Rating: 1,
      Description: "If I could give it no stars, I would definitely do so. I recently purchased a new home that came with solar installed by Lifestyle Energy...",
      When: "a year ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnTUNgNk5IVFd3EAE",
      text_original: "If I could give it no stars, I would definitely do so. I recently purchased a new home that came with solar installed by Lifestyle Energy. I’ve been in communication with its representative and have emailed and called the company WAY TOO MANY TIMES and yet no response… Their customer service is terrible!!!! I would not recommend at all...",
      reply_text_original: "We sincerely apologize for the extended wait regarding your PTO from PG&E. We understand that this delay impacted the activation of your solar system, and we truly appreciate your patience throughout this process. In your case specifically, we encountered some clerical errors with your home's final inspection card that required assistance from the City to resolve...\n\nIf you have any further questions or concerns, please don't hesitate to reach out to us at (559) 228-0229 or via email at support@lifestyleenergy.com",
      published_at: "2025-02-13T20:41:04.937461Z"
    }
  ]
}

// Data fetching with fallback
const { data: liveData } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => liveData.value || embeddedData)

// --- Derived Reactive Properties ---
const title = computed(() => cleanString(b.value?.title) || 'Lifestyle Energy')
const category = computed(() => cleanString(b.value?.category) || 'Solar energy company')
const phone = computed(() => cleanString(b.value?.phone) || '(855) 533-5848')
const phoneClean = computed(() => phone.value.replace(/[^0-9+]/g, ''))
const addressStr = computed(() => cleanString(b.value?.address) || '4525 W Shaw Ave, Fresno, CA 93722')
const cityState = computed(() => {
  const city = cleanString(b.value?.complete_address?.city) || 'Fresno'
  const state = cleanString(b.value?.complete_address?.state) || 'California'
  return `${city}, ${state}`
})

const rating = computed(() => safeNumber(b.value?.review_rating) || 2.8)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 24)

const ratingPerStar = computed(() => {
  const raw = b.value?.reviews_per_rating || {}
  return {
    5: safeNumber(raw['5']) || 11,
    4: safeNumber(raw['4']) || 0,
    3: safeNumber(raw['3']) || 0,
    2: safeNumber(raw['2']) || 0,
    1: safeNumber(raw['1']) || 13
  }
})

const mapLink = computed(() => {
  const link = cleanString(b.value?.link)
  if (isValidHttpUrl(link)) return link
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressStr.value)}`
})

const mapEmbedUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude) || safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude) || safeNumber(b.value?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(addressStr.value)}&z=15&output=embed`
})

const enabledAboutOptions = computed(() => {
  const groups = safeArray(b.value?.about)
  const result: Array<{ groupName: string; name: string }> = []
  groups.forEach((g: any) => {
    const gName = cleanString(g?.name)
    const opts = safeArray(g?.options)
    opts.forEach((opt: any) => {
      if (opt?.enabled === true) {
        const name = cleanString(opt?.name)
        if (name) {
          result.push({ groupName: gName, name })
        }
      }
    })
  })
  return result
})

const allImages = computed(() => {
  const list: Array<{ url: string; alt: string; isCustomer: boolean }> = []
  
  const thumb = cleanString(b.value?.thumbnail)
  if (isValidHttpUrl(thumb)) {
    list.push({ url: thumb, alt: `${title.value} Solar Facility & Operations`, isCustomer: false })
  }
  
  const revs = safeArray(b.value?.user_reviews)
  revs.forEach((r: any) => {
    const imgs = safeArray(r?.Images)
    const author = cleanString(r?.Name) || 'Homeowner'
    imgs.forEach((imgUrl: any) => {
      const u = cleanString(imgUrl)
      if (isValidHttpUrl(u) && !list.some(item => item.url === u)) {
        list.push({ url: u, alt: `Residential solar equipment photo shared by ${author}`, isCustomer: true })
      }
    })
  })

  return list.slice(0, 9)
})

const reviewsList = computed(() => {
  const raw = safeArray(b.value?.user_reviews)
  const result: Array<{
    id: string
    name: string
    picture: string
    rating: number
    text: string
    publishedAt: string
    reply?: string
  }> = []
  const seen = new Set<string>()

  raw.forEach((r: any) => {
    const id = cleanString(r?.review_id) || cleanString(r?.Name) || Math.random().toString()
    if (seen.has(id)) return
    seen.add(id)

    const text = cleanString(r?.text_original) || cleanString(r?.text_translated) || cleanString(r?.Description)
    if (!text) return

    const name = cleanString(r?.Name) || 'Fresno Homeowner'
    const picture = cleanString(r?.ProfilePicture)
    const ratingVal = safeNumber(r?.Rating) || safeNumber(r?.rating_float) || 1
    const publishedAt = cleanString(r?.published_at)
    const when = cleanString(r?.When)
    const reply = cleanString(r?.reply_text_original)

    result.push({
      id,
      name,
      picture: isValidHttpUrl(picture) ? picture : '',
      rating: ratingVal,
      text,
      publishedAt: publishedAt ? new Date(publishedAt).toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' }) : when || 'Recent',
      reply
    })
  })

  return result.slice(0, 6)
})

// --- Hours & Mounting ---
const isMounted = ref(false)
const activeDayName = ref<string | null>(null)
const mobileMenuOpen = ref(false)
const expandedReviewIds = ref<Record<string, boolean>>({})

const hoursData = computed(() => {
  const raw = b.value?.open_hours || {}
  const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  
  return daysOrder.map(day => {
    const ranges = safeArray(raw[day])
    const timeStr = ranges.length > 0 ? ranges.join(', ') : 'Closed'
    const isClosed = timeStr.toLowerCase().includes('closed')
    return {
      day,
      time: timeStr,
      isClosed
    }
  })
})

const currentYear = computed(() => new Date().getFullYear())

onMounted(() => {
  isMounted.value = true
  try {
    const now = new Date()
    const dayFormatter = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: cleanString(b.value?.timezone) || 'America/Los_Angeles'
    })
    activeDayName.value = dayFormatter.format(now)
  } catch {
    activeDayName.value = null
  }
})

// --- SEO & Schema.org ---
useSeoMeta({
  title: `${title.value} | ${category.value} in Fresno, CA`,
  description: `Lifestyle Energy is a ${category.value.toLowerCase()} located at 4525 W Shaw Ave, Fresno, CA. Residential solar panel support, battery installations, and interconnection service.`,
  ogTitle: `${title.value} | ${category.value} in Fresno, CA`,
  ogDescription: `Lifestyle Energy in Fresno, CA. Solar power system support, activation assistance, and battery storage coordination. Call (855) 533-5848.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | ${category.value} in Fresno, CA`,
  twitterDescription: `Lifestyle Energy in Fresno, CA. Residential solar power solutions and system support.`
})

// Mandatory Open Graph Declarations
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

const faqItems = [
  {
    q: 'What are Lifestyle Energy’s office hours in Fresno?',
    a: 'Lifestyle Energy office hours are Monday, Tuesday, Wednesday, and Friday from 8:00 AM to 5:00 PM. The office is closed on Thursdays, Saturdays, and Sundays.'
  },
  {
    q: 'Where is Lifestyle Energy located?',
    a: 'Lifestyle Energy is based at 4525 W Shaw Ave, Fresno, CA 93722. The office features wheelchair accessible entrance doors and dedicated parking.'
  },
  {
    q: 'How can customers reach customer support?',
    a: 'You can reach customer support by calling (855) 533-5848 during business hours, or by submitting a direct enquiry through our website contact form.'
  },
  {
    q: 'What solar systems and equipment are supported?',
    a: 'Lifestyle Energy coordinates residential roof-mounted solar photovoltaic panels, backup battery storage units, and utility interconnection documentation.'
  },
  {
    q: 'Does Lifestyle Energy assist new home buyers with solar activation?',
    a: 'Yes, Lifestyle Energy works with residential homebuilders (such as San Joaquin Valley Homes) to configure initial solar power equipment and support PTO application status.'
  }
]

useSchemaOrg([
  defineWebSite({
    name: title.value
  }),
  defineLocalBusiness({
    '@type': 'HomeAndConstructionBusiness',
    name: title.value,
    description: `Solar energy company located at ${addressStr.value}`,
    telephone: phone.value,
    address: {
      streetAddress: '4525 W Shaw Ave',
      addressLocality: 'Fresno',
      addressRegion: 'CA',
      postalCode: '93722',
      addressCountry: 'US'
    },
    geo: {
      latitude: 36.8070419,
      longitude: -119.8741759
    },
    openingHoursSpecification: [
      {
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Friday'],
        opens: '08:00',
        closes: '17:00'
      }
    ],
    aggregateRating: {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    }
  }),
  defineFAQPage({
    mainEntity: faqItems.map(item => ({
      question: item.q,
      answer: item.a
    }))
  })
])

// --- Contact Form Handling ---
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')
const formNotice = ref('')

function toggleReviewExpand(id: string) {
  expandedReviewIds.value[id] = !expandedReviewIds.value[id]
}

function handleFormSubmit() {
  formErrorMessage.value = ''
  formNotice.value = ''

  // Honeypot trap check
  if (cleanString(formState.value.website)) {
    formStatus.value = 'success'
    formNotice.value = 'Your email app should have opened. If it did not, contact us directly at support@lifestyleenergy.com.'
    return
  }

  const nameClean = cleanString(formState.value.name)
  const emailClean = cleanString(formState.value.email)
  const phoneCleanVal = cleanString(formState.value.phone)
  const messageClean = cleanString(formState.value.message)

  if (!nameClean) {
    formErrorMessage.value = 'Please enter your name.'
    return
  }
  if (nameClean.length > 100) {
    formErrorMessage.value = 'Name cannot exceed 100 characters.'
    return
  }

  if (!emailClean) {
    formErrorMessage.value = 'Please enter your email address.'
    return
  }
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(emailClean) || emailClean.length > 254) {
    formErrorMessage.value = 'Please enter a valid email address.'
    return
  }

  if (phoneCleanVal && phoneCleanVal.length > 30) {
    formErrorMessage.value = 'Phone number cannot exceed 30 characters.'
    return
  }

  if (!messageClean) {
    formErrorMessage.value = 'Please enter a message.'
    return
  }
  if (messageClean.length > 2000) {
    formErrorMessage.value = 'Message cannot exceed 2000 characters.'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'support@lifestyleenergy.com'
  const subject = `Enquiry from ${nameClean} via website`
  let body = `Name: ${nameClean}\nEmail: ${emailClean}\n`
  if (phoneCleanVal) {
    body += `Phone: ${phoneCleanVal}\n`
  }
  body += `\nMessage:\n${messageClean}\n`

  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formNotice.value = `Your email client should have opened with your message ready. If it did not, call us directly at ${phone.value} or email ${recipient}.`
  } catch {
    formStatus.value = 'error'
    formErrorMessage.value = `Unable to automatically open your email app. Please send your message directly to ${recipient}.`
  }
}
</script>

<template>
  <div class="min-h-screen bg-slate-50 text-slate-800 font-sans selection:bg-sky-100 selection:text-sky-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    
    <!-- Accessibility Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-sky-700 font-semibold shadow-lg rounded-b-lg">
      Skip to main content
    </a>

    <!-- Sticky Navigation Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        
        <!-- Logo / Title -->
        <a href="#hero" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-sky-500 rounded-lg p-1">
          <div class="size-10 rounded-xl bg-(--brand) text-white flex items-center justify-center font-bold text-xl shadow-xs group-hover:bg-(--brand-dark) transition-colors">
            <UIcon name="i-lucide-sun" class="size-6 text-amber-300" />
          </div>
          <div class="flex flex-col">
            <span class="text-xl font-bold tracking-tight text-slate-900 group-hover:text-sky-700 transition-colors">{{ title }}</span>
            <span class="text-xs text-slate-500 font-medium">{{ category }} • Fresno, CA</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-6 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-sky-600 focus:outline-hidden focus:text-sky-600 transition-colors">About</a>
          <a href="#services" class="hover:text-sky-600 focus:outline-hidden focus:text-sky-600 transition-colors">Services</a>
          <a href="#highlights" class="hover:text-sky-600 focus:outline-hidden focus:text-sky-600 transition-colors">Highlights</a>
          <a href="#gallery" class="hover:text-sky-600 focus:outline-hidden focus:text-sky-600 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-sky-600 focus:outline-hidden focus:text-sky-600 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-sky-600 focus:outline-hidden focus:text-sky-600 transition-colors">Hours</a>
          <a href="#location" class="hover:text-sky-600 focus:outline-hidden focus:text-sky-600 transition-colors">Location</a>
          <a href="#faq" class="hover:text-sky-600 focus:outline-hidden focus:text-sky-600 transition-colors">FAQ</a>
        </nav>

        <!-- Call CTA Desktop -->
        <div class="hidden md:flex items-center gap-3">
          <a
            :href="`tel:${phoneClean}`"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm shadow-xs transition-colors focus:outline-hidden focus:ring-2 focus:ring-sky-500"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <div class="flex md:hidden">
          <button
            type="button"
            class="p-2.5 text-slate-700 hover:text-slate-900 hover:bg-slate-100 rounded-lg focus:outline-hidden focus:ring-2 focus:ring-sky-500"
            :aria-expanded="mobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle navigation menu"
            @click="mobileMenuOpen = !mobileMenuOpen"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div
        id="mobile-menu"
        v-aria-expanded="mobileMenuOpen"
        v-show="mobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3"
      >
        <a
          href="#about"
          class="block px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md"
          @click="mobileMenuOpen = false"
        >About Us</a>
        <a
          href="#services"
          class="block px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md"
          @click="mobileMenuOpen = false"
        >Solar Services</a>
        <a
          href="#highlights"
          class="block px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md"
          @click="mobileMenuOpen = false"
        >Company Highlights</a>
        <a
          href="#gallery"
          class="block px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md"
          @click="mobileMenuOpen = false"
        >Installation Gallery</a>
        <a
          href="#reviews"
          class="block px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md"
          @click="mobileMenuOpen = false"
        >Customer Feedback</a>
        <a
          href="#hours"
          class="block px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md"
          @click="mobileMenuOpen = false"
        >Office Hours</a>
        <a
          href="#location"
          class="block px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md"
          @click="mobileMenuOpen = false"
        >Location & Map</a>
        <a
          href="#contact"
          class="block px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md"
          @click="mobileMenuOpen = false"
        >Contact Support</a>
        <div class="pt-2">
          <a
            :href="`tel:${phoneClean}`"
            class="flex items-center justify-center gap-2 w-full py-3 bg-(--brand) text-white font-semibold rounded-lg text-center"
            @click="mobileMenuOpen = false"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call {{ phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <!-- Main Content Container -->
    <main id="main-content" class="pb-24 md:pb-16">
      
      <!-- HERO SECTION -->
      <section id="hero" class="relative bg-linear-to-b from-sky-50/70 via-white to-slate-50 pt-12 pb-16 lg:pt-20 lg:pb-24 border-b border-slate-200/60 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Copy Column -->
            <div class="lg:col-span-7 space-y-6">
              
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-sky-100/80 border border-sky-200 text-sky-800 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-map-pin" class="size-3.5 text-sky-600" />
                <span>Serving Fresno, CA & San Joaquin Valley</span>
              </div>

              <!-- H1 Heading -->
              <h1 class="text-4xl sm:text-5xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.15]">
                {{ title }}
              </h1>

              <!-- Intro Statement -->
              <p class="text-lg text-slate-600 leading-relaxed max-w-2xl text-pretty">
                Residential solar energy system coordination, battery storage support, and utility interconnection assistance for homeowners in Fresno, California.
              </p>

              <!-- Star Rating Summary Pill -->
              <div class="flex flex-wrap items-center gap-4 py-2">
                <div class="flex items-center gap-1.5 bg-white px-3.5 py-2 rounded-lg border border-slate-200 shadow-xs">
                  <div class="flex items-center text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                  </div>
                  <span class="font-bold text-slate-900 text-sm ml-1">{{ rating }} / 5.0</span>
                  <span class="text-slate-400 text-xs">({{ reviewCount }} Google Reviews)</span>
                </div>
                
                <div class="flex items-center gap-2 text-xs font-medium text-slate-600 bg-emerald-50 text-emerald-800 px-3 py-2 rounded-lg border border-emerald-200">
                  <UIcon name="i-lucide-shield-check" class="size-4 text-emerald-600 shrink-0" />
                  <span>Licensed Solar Contractor Facility</span>
                </div>
              </div>

              <!-- CTA Buttons -->
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a
                  :href="`tel:${phoneClean}`"
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold shadow-md shadow-sky-500/10 transition-all focus:outline-hidden focus:ring-2 focus:ring-sky-500"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                  <span>Call (855) 533-5848</span>
                </a>
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white hover:bg-slate-50 text-slate-700 font-semibold border border-slate-300 shadow-xs transition-colors focus:outline-hidden focus:ring-2 focus:ring-sky-500"
                >
                  <UIcon name="i-lucide-mail" class="size-5 text-slate-500" />
                  <span>Send Support Message</span>
                </a>
              </div>

            </div>

            <!-- Right Visual Column -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden bg-slate-900 shadow-xl border border-slate-200">
                
                <!-- Display Image or CSS Solar Visual -->
                <div v-if="allImages.length > 0" class="aspect-4/3 relative">
                  <img
                    :src="allImages[0].url"
                    :alt="allImages[0].alt"
                    referrerpolicy="no-referrer"
                    decoding="async"
                    loading="eager"
                    fetchpriority="high"
                    class="w-full h-full object-cover"
                    @error="handleImageError"
                  />
                  <div class="absolute inset-0 bg-linear-to-t from-slate-950/80 via-transparent to-transparent"></div>
                  <div class="absolute bottom-4 left-4 right-4 text-white">
                    <p class="text-xs font-semibold text-sky-300 uppercase tracking-wider">Fresno Headquarters</p>
                    <p class="text-sm font-medium text-slate-100">4525 W Shaw Ave, Fresno, CA</p>
                  </div>
                </div>

                <!-- Fallback Graphic Illustration if image fails -->
                <div v-else class="aspect-4/3 bg-linear-to-br from-slate-800 via-sky-950 to-slate-900 p-8 flex flex-col justify-between text-white">
                  <div class="flex items-center justify-between">
                    <div class="p-3 rounded-xl bg-white/10 backdrop-blur-md">
                      <UIcon name="i-lucide-zap" class="size-8 text-amber-400" />
                    </div>
                    <span class="text-xs font-semibold px-2.5 py-1 rounded-full bg-sky-500/20 text-sky-300 border border-sky-400/30">Solar Infrastructure</span>
                  </div>
                  
                  <div class="space-y-2">
                    <h3 class="text-2xl font-bold text-white">Residential Solar & Storage</h3>
                    <p class="text-sm text-slate-300">Providing technical service and utility PTO assistance in Fresno and surrounding areas.</p>
                  </div>
                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR SECTION -->
      <section id="highlights" class="py-12 bg-white border-b border-slate-200/60 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
            
            <div class="bg-slate-50 p-5 rounded-xl border border-slate-200/80 flex items-start gap-4">
              <div class="p-2.5 rounded-lg bg-sky-100 text-sky-700 shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-bold text-slate-400 uppercase tracking-wider">Location</p>
                <p class="text-sm font-semibold text-slate-900 mt-0.5">{{ addressStr }}</p>
                <p class="text-xs text-slate-500">Fresno, CA</p>
              </div>
            </div>

            <div class="bg-slate-50 p-5 rounded-xl border border-slate-200/80 flex items-start gap-4">
              <div class="p-2.5 rounded-lg bg-amber-100 text-amber-700 shrink-0">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-bold text-slate-400 uppercase tracking-wider">Office Hours</p>
                <p class="text-sm font-semibold text-slate-900 mt-0.5">Mon–Wed, Fri 8 AM–5 PM</p>
                <p class="text-xs text-slate-500">Thu, Sat, Sun Closed</p>
              </div>
            </div>

            <div class="bg-slate-50 p-5 rounded-xl border border-slate-200/80 flex items-start gap-4">
              <div class="p-2.5 rounded-lg bg-emerald-100 text-emerald-700 shrink-0">
                <UIcon name="i-lucide-accessibility" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-bold text-slate-400 uppercase tracking-wider">Accessibility</p>
                <p class="text-sm font-semibold text-slate-900 mt-0.5">Accessible Facility</p>
                <p class="text-xs text-slate-500">Wheelchair entrance & parking</p>
              </div>
            </div>

            <div class="bg-slate-50 p-5 rounded-xl border border-slate-200/80 flex items-start gap-4">
              <div class="p-2.5 rounded-lg bg-indigo-100 text-indigo-700 shrink-0">
                <UIcon name="i-lucide-phone" class="size-6" />
              </div>
              <div>
                <p class="text-xs font-bold text-slate-400 uppercase tracking-wider">Direct Line</p>
                <a :href="`tel:${phoneClean}`" class="text-sm font-semibold text-sky-700 hover:underline mt-0.5 block">{{ phone }}</a>
                <p class="text-xs text-slate-500">Call for assistance</p>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 md:py-20 bg-slate-50 border-b border-slate-200/60 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-sky-700 text-xs font-bold uppercase tracking-wider">
                <UIcon name="i-lucide-building-2" class="size-4" />
                <span>About Lifestyle Energy</span>
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight text-balance">
                Solar Infrastructure & Service in Fresno
              </h2>

              <p class="text-slate-600 leading-relaxed text-pretty">
                Lifestyle Energy is a specialized solar energy company based at 4525 W Shaw Ave in Fresno, California. We focus on residential solar power system setup, backup battery storage installations, and utility interconnection administrative support for homeowners and newly constructed residential developments.
              </p>

              <p class="text-slate-600 leading-relaxed text-pretty">
                Whether assisting homeowners with activation procedures or resolving Permission to Operate (PTO) administrative updates with regional electricity providers, our local office works directly with customers to maintain operational solar equipment.
              </p>

              <!-- Enabled Attributes List -->
              <div class="pt-4 border-t border-slate-200">
                <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider mb-3">Facility Amenities & Features</h3>
                <div class="flex flex-wrap gap-3">
                  <div v-for="(item, idx) in enabledAboutOptions" :key="idx" class="inline-flex items-center gap-2 px-3 py-1.5 rounded-lg bg-white border border-slate-200 text-sm font-medium text-slate-700 shadow-2xs">
                    <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-600" />
                    <span>{{ item.name }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Two-Column Editorial Card -->
            <div class="lg:col-span-6">
              <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-sm space-y-6">
                <div class="border-b border-slate-100 pb-4">
                  <h3 class="text-xl font-bold text-slate-900">Company Overview</h3>
                  <p class="text-xs text-slate-500 mt-1">Verified Google Business Profile Facts</p>
                </div>

                <dl class="grid grid-cols-1 sm:grid-cols-2 gap-4 text-sm">
                  <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
                    <dt class="text-xs font-semibold text-slate-400 uppercase">Primary Category</dt>
                    <dd class="text-base font-bold text-slate-900 mt-1">{{ category }}</dd>
                  </div>

                  <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
                    <dt class="text-xs font-semibold text-slate-400 uppercase">County & Region</dt>
                    <dd class="text-base font-bold text-slate-900 mt-1">{{ cityState }}</dd>
                  </div>

                  <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
                    <dt class="text-xs font-semibold text-slate-400 uppercase">Customer Support</dt>
                    <dd class="text-base font-bold text-slate-900 mt-1">{{ phone }}</dd>
                  </div>

                  <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
                    <dt class="text-xs font-semibold text-slate-400 uppercase">Public Reviews</dt>
                    <dd class="text-base font-bold text-slate-900 mt-1">{{ reviewCount }} Verified Reviews</dd>
                  </div>
                </dl>

                <div class="p-4 rounded-xl bg-sky-50/70 border border-sky-100 flex items-start gap-3">
                  <UIcon name="i-lucide-info" class="size-5 text-sky-600 shrink-0 mt-0.5" />
                  <p class="text-xs text-sky-900 leading-relaxed">
                    Our Fresno headquarters manages scheduling, technician dispatching, and utility PTO status updates for home installations across the Central Valley.
                  </p>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-16 md:py-20 bg-white border-b border-slate-200/60 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 text-sky-700 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-sun" class="size-4" />
              <span>Solar Solutions</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Our Core Services & Operations
            </h2>
            <p class="text-slate-600 leading-relaxed">
              Supporting residential solar energy installations, utility PTO coordination, and battery storage solutions in Fresno and neighboring communities.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-slate-50 rounded-2xl p-8 border border-slate-200/80 hover:border-sky-300 transition-colors flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center">
                  <UIcon name="i-lucide-sun-medium" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Residential Solar Panels</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Roof-mounted photovoltaic panel installation for residential developments and single-family homes, generating clean energy from solar irradiance.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-200/60 mt-6">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-sky-700 hover:text-sky-800">
                  <span>Inquire about solar systems</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-slate-50 rounded-2xl p-8 border border-slate-200/80 hover:border-sky-300 transition-colors flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-sky-100 text-sky-700 flex items-center justify-center">
                  <UIcon name="i-lucide-battery-charging" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Backup Battery Systems</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Home battery storage system installation and configuration, providing energy storage capability for essential appliances during grid outages.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-200/60 mt-6">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-sky-700 hover:text-sky-800">
                  <span>Request battery info</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-slate-50 rounded-2xl p-8 border border-slate-200/80 hover:border-sky-300 transition-colors flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-emerald-100 text-emerald-700 flex items-center justify-center">
                  <UIcon name="i-lucide-file-text" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">PTO & Interconnection</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Working alongside regional electric utilities to submit documentation, process inspection cards, and secure Permission to Operate (PTO).
                </p>
              </div>
              <div class="pt-6 border-t border-slate-200/60 mt-6">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-sky-700 hover:text-sky-800">
                  <span>Contact support team</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section id="gallery" v-if="allImages.length >= 3" class="py-16 md:py-20 bg-slate-50 border-b border-slate-200/60 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-12 space-y-3">
            <div class="inline-flex items-center gap-2 text-sky-700 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-camera" class="size-4" />
              <span>Visual Gallery</span>
            </div>
            <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
              Customer & Installation Photos
            </h2>
            <p class="text-slate-600 text-sm">
              Authentic customer-submitted review photos illustrating installed solar backup batteries and equipment.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
            <div
              v-for="(img, idx) in allImages"
              :key="idx"
              class="relative rounded-xl overflow-hidden bg-slate-200 aspect-4/3 group border border-slate-200 shadow-xs"
            >
              <img
                :src="img.url"
                :alt="img.alt"
                referrerpolicy="no-referrer"
                decoding="async"
                loading="lazy"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                @error="handleImageError"
              />
              <div class="absolute bottom-0 inset-x-0 bg-linear-to-t from-slate-950/80 to-transparent p-3 text-white text-xs">
                <span v-if="img.isCustomer" class="inline-block px-2 py-0.5 rounded-xs bg-amber-500/80 text-amber-950 font-bold text-[10px] uppercase mb-1">Customer Photo</span>
                <p class="truncate text-slate-200">{{ img.alt }}</p>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- MID-PAGE CTA BANNER -->
      <section class="py-16 bg-slate-900 text-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-white max-w-3xl mx-auto">
            Need Support Regarding Your Solar Activation or Installation?
          </h2>
          <p class="text-slate-300 max-w-2xl mx-auto text-base">
            Reach out directly to our Fresno office at (855) 533-5848 during business hours for assistance with your residential solar energy system.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a
              :href="`tel:${phoneClean}`"
              class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-base transition-colors"
            >
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call (855) 533-5848</span>
            </a>
            <a
              href="#contact"
              class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl bg-white/10 hover:bg-white/20 text-white border border-white/20 font-semibold text-base transition-colors"
            >
              <UIcon name="i-lucide-mail" class="size-5" />
              <span>Send Online Message</span>
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-16 md:py-20 bg-white border-b border-slate-200/60 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-14 space-y-3">
            <div class="inline-flex items-center gap-2 text-sky-700 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-message-square" class="size-4" />
              <span>Customer Feedback</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Selected Customer Reviews & Public Feedback
            </h2>
            <p class="text-slate-600 text-sm">
              Public Google reviews from homeowners regarding solar equipment, scheduling, and utility PTO activation.
            </p>
          </div>

          <!-- Overall Rating & Rating Distribution Grid -->
          <div class="max-w-4xl mx-auto bg-slate-50 p-8 rounded-2xl border border-slate-200 mb-12 grid grid-cols-1 md:grid-cols-12 gap-8 items-center">
            
            <div class="md:col-span-5 text-center md:text-left space-y-2">
              <p class="text-5xl font-extrabold text-slate-900">{{ rating }}</p>
              <div class="flex items-center justify-center md:justify-start text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
              </div>
              <p class="text-sm font-medium text-slate-600">Based on {{ reviewCount }} verified public Google reviews</p>
            </div>

            <!-- Star Breakdown Bars -->
            <div class="md:col-span-7 space-y-2 text-xs">
              <div v-for="star in [5, 4, 3, 2, 1]" :key="star" class="flex items-center gap-3">
                <span class="w-12 font-medium text-slate-600 text-right">{{ star }} stars</span>
                <div class="grow h-2.5 bg-slate-200 rounded-full overflow-hidden">
                  <div
                    class="h-full bg-amber-400 rounded-full"
                    :style="{ width: `${(ratingPerStar[star as keyof typeof ratingPerStar] / reviewCount) * 100}%` }"
                  ></div>
                </div>
                <span class="w-8 font-semibold text-slate-700 text-right">{{ ratingPerStar[star as keyof typeof ratingPerStar] }}</span>
              </div>
            </div>

          </div>

          <!-- Selected Customer Review Cards -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div
              v-for="rev in reviewsList"
              :key="rev.id"
              class="bg-slate-50 p-6 rounded-2xl border border-slate-200/90 flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                
                <!-- Reviewer Header -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="rev.picture"
                      :src="rev.picture"
                      :alt="`${rev.name} profile picture`"
                      referrerpolicy="no-referrer"
                      decoding="async"
                      loading="lazy"
                      class="size-10 rounded-full object-cover bg-slate-200 border border-slate-300"
                      @error="handleImageError"
                    />
                    <div v-else class="size-10 rounded-full bg-sky-700 text-white font-bold flex items-center justify-center text-sm">
                      {{ rev.name.charAt(0) }}
                    </div>
                    <div>
                      <p class="font-bold text-slate-900 text-sm">{{ rev.name }}</p>
                      <p class="text-xs text-slate-500">{{ rev.publishedAt }}</p>
                    </div>
                  </div>

                  <!-- Star Rating -->
                  <div class="flex items-center text-amber-400">
                    <UIcon
                      v-for="s in 5"
                      :key="s"
                      name="i-lucide-star"
                      :class="[
                        'size-4',
                        s <= rev.rating ? 'fill-amber-400 text-amber-400' : 'text-slate-300'
                      ]"
                    />
                  </div>
                </div>

                <!-- Review Content -->
                <div class="text-slate-700 text-sm leading-relaxed">
                  <p :class="{ 'line-clamp-4': !expandedReviewIds[rev.id] }">
                    "{{ rev.text }}"
                  </p>
                  <button
                    v-if="rev.text.length > 200"
                    type="button"
                    class="text-xs font-bold text-sky-700 hover:underline mt-2 inline-block focus:outline-hidden"
                    @click="toggleReviewExpand(rev.id)"
                  >
                    {{ expandedReviewIds[rev.id] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>

              </div>

              <!-- Owner Reply if exists -->
              <div v-if="rev.reply" class="p-4 rounded-xl bg-white border border-slate-200 text-xs space-y-1 mt-4">
                <p class="font-bold text-slate-900 flex items-center gap-1.5">
                  <UIcon name="i-lucide-corner-down-right" class="size-3.5 text-sky-600" />
                  <span>Response from Lifestyle Energy Support</span>
                </p>
                <p class="text-slate-600 leading-relaxed italic">
                  "{{ rev.reply }}"
                </p>
              </div>

            </div>
          </div>

          <!-- Review Disclaimer -->
          <div class="mt-8 text-center text-xs text-slate-500 max-w-2xl mx-auto">
            Reviews sourced directly from public Google Business Profile feedback. Original wording and ratings preserved verbatim.
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 bg-slate-50 border-b border-slate-200/60 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center mb-10 space-y-3">
            <div class="inline-flex items-center gap-2 text-sky-700 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-calendar" class="size-4" />
              <span>Office Schedule</span>
            </div>
            <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
              Business Hours of Operation
            </h2>
            <p class="text-slate-600 text-sm">
              Fresno support office hours (America/Los_Angeles timezone).
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden">
            <ul class="divide-y divide-slate-100 text-sm">
              <li
                v-for="h in hoursData"
                :key="h.day"
                :class="[
                  'px-6 py-4 flex items-center justify-between transition-colors',
                  isMounted && activeDayName === h.day ? 'bg-sky-50/80 font-bold text-sky-900' : 'text-slate-700'
                ]"
              >
                <div class="flex items-center gap-3">
                  <span class="w-28 font-semibold">{{ h.day }}</span>
                  <span v-if="isMounted && activeDayName === h.day" class="px-2 py-0.5 rounded-full bg-sky-200 text-sky-800 text-xs font-bold uppercase">
                    Today
                  </span>
                </div>
                <div class="font-medium">
                  <span v-if="h.isClosed" class="text-slate-400 italic">Closed</span>
                  <span v-else class="text-slate-900">{{ h.time }}</span>
                </div>
              </li>
            </ul>
          </div>

        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-16 md:py-20 bg-white border-b border-slate-200/60 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-sky-700 text-xs font-bold uppercase tracking-wider">
                <UIcon name="i-lucide-map-pin" class="size-4" />
                <span>Find Us</span>
              </div>

              <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
                Our Office Location
              </h2>

              <p class="text-slate-600 leading-relaxed text-sm">
                Lifestyle Energy headquarters is conveniently located on West Shaw Avenue in Fresno, CA, providing administrative and technical support for regional solar projects.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-building" class="size-5 text-sky-600 shrink-0 mt-0.5" />
                  <div>
                    <p class="font-bold text-slate-900 text-sm">Address</p>
                    <p class="text-slate-600 text-sm">{{ addressStr }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-sky-600 shrink-0 mt-0.5" />
                  <div>
                    <p class="font-bold text-slate-900 text-sm">Telephone</p>
                    <a :href="`tel:${phoneClean}`" class="text-sky-700 hover:underline font-semibold text-sm">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-navigation" class="size-5 text-sky-600 shrink-0 mt-0.5" />
                  <div>
                    <p class="font-bold text-slate-900 text-sm">Plus Code</p>
                    <p class="text-slate-600 text-sm">R44G+R8 Fresno, California</p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a
                  :href="mapLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-sm font-semibold transition-colors"
                >
                  <UIcon name="i-lucide-external-link" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Google Maps Embed -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-slate-200 shadow-md aspect-16/10 bg-slate-100 relative">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Lifestyle Energy Google Map Location"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="py-16 md:py-20 bg-slate-50 border-b border-slate-200/60 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center mb-12 space-y-3">
            <div class="inline-flex items-center gap-2 text-sky-700 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-help-circle" class="size-4" />
              <span>Frequently Asked Questions</span>
            </div>
            <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
              Questions & Answers
            </h2>
            <p class="text-slate-600 text-sm">
              Common questions about Lifestyle Energy services, hours, and location.
            </p>
          </div>

          <div class="space-y-4">
            <details
              v-for="(faq, idx) in faqItems"
              :key="idx"
              class="group bg-white p-6 rounded-2xl border border-slate-200/90 shadow-2xs transition-all text-sm"
            >
              <summary class="font-bold text-slate-900 text-base cursor-pointer list-none flex items-center justify-between gap-4 focus:outline-hidden">
                <span>{{ faq.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform shrink-0" />
              </summary>
              <p class="text-slate-600 leading-relaxed mt-4 pt-4 border-t border-slate-100">
                {{ faq.a }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION -->
      <section id="contact" class="py-16 md:py-20 bg-white border-b border-slate-200/60 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Direct Contact Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-sky-700 text-xs font-bold uppercase tracking-wider">
                <UIcon name="i-lucide-mail" class="size-4" />
                <span>Get In Touch</span>
              </div>

              <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
                Contact Customer Support
              </h2>

              <p class="text-slate-600 text-sm leading-relaxed">
                Have questions regarding your residential solar panels, battery storage unit, or utility interconnection documentation? Fill out the form or call our Fresno support desk directly.
              </p>

              <div class="space-y-4 pt-4 border-t border-slate-100">
                <div class="p-4 rounded-xl bg-slate-50 border border-slate-200/80 flex items-start gap-4">
                  <div class="p-2.5 rounded-lg bg-sky-100 text-sky-700 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase">Customer Service Phone</p>
                    <a :href="`tel:${phoneClean}`" class="text-base font-bold text-sky-700 hover:underline mt-0.5 block">{{ phone }}</a>
                    <p class="text-xs text-slate-500">Mon, Tue, Wed, Fri (8 AM–5 PM)</p>
                  </div>
                </div>

                <div class="p-4 rounded-xl bg-slate-50 border border-slate-200/80 flex items-start gap-4">
                  <div class="p-2.5 rounded-lg bg-indigo-100 text-indigo-700 shrink-0">
                    <UIcon name="i-lucide-mail" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase">Direct Email</p>
                    <a href="mailto:support@lifestyleenergy.com" class="text-base font-bold text-sky-700 hover:underline mt-0.5 block">support@lifestyleenergy.com</a>
                    <p class="text-xs text-slate-500">Official Support Mailbox</p>
                  </div>
                </div>

                <div class="p-4 rounded-xl bg-slate-50 border border-slate-200/80 flex items-start gap-4">
                  <div class="p-2.5 rounded-lg bg-emerald-100 text-emerald-700 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase">Office Location</p>
                    <p class="text-sm font-semibold text-slate-900 mt-0.5">{{ addressStr }}</p>
                  </div>
                </div>
              </div>

            </div>

            <!-- Native Accessible HTML Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200/90 shadow-xs">
                
                <h3 class="text-xl font-bold text-slate-900 mb-2">Send an Online Enquiry</h3>
                <p class="text-xs text-slate-500 mb-6">
                  Fill out your details below. Submitting this form prepares your message inside your email application ready to send.
                </p>

                <form @submit.prevent="handleFormSubmit" class="space-y-4" novalidate>
                  
                  <!-- Honeypot Input (Visually Hidden) -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="website-field">Website</label>
                    <input
                      id="website-field"
                      v-model="formState.website"
                      type="text"
                      tabindex="-1"
                      autocomplete="off"
                    />
                  </div>

                  <!-- Name Input -->
                  <div>
                    <label for="form-name" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                      Full Name <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="form-name"
                      v-model="formState.name"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="e.g. Jane Doe"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:border-sky-500"
                    />
                  </div>

                  <!-- Email Input -->
                  <div>
                    <label for="form-email" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="form-email"
                      v-model="formState.email"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="e.g. jane@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:border-sky-500"
                    />
                  </div>

                  <!-- Phone Input (Optional) -->
                  <div>
                    <label for="form-phone" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      id="form-phone"
                      v-model="formState.phone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="e.g. (559) 555-0199"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:border-sky-500"
                    />
                  </div>

                  <!-- Message Textarea -->
                  <div>
                    <label for="form-message" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                      Your Message <span class="text-red-500">*</span>
                    </label>
                    <textarea
                      id="form-message"
                      v-model="formState.message"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="How can we help with your solar system or installation?"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:border-sky-500 resize-y"
                    ></textarea>
                  </div>

                  <!-- Inline Validation Error -->
                  <div v-if="formErrorMessage" class="p-3 rounded-lg bg-red-50 border border-red-200 text-red-700 text-xs font-medium" aria-live="polite">
                    {{ formErrorMessage }}
                  </div>

                  <!-- Inline Success Feedback -->
                  <div v-if="formNotice" class="p-4 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs font-medium space-y-1" aria-live="polite">
                    <p class="font-bold">Message Ready</p>
                    <p>{{ formNotice }}</p>
                  </div>

                  <!-- Explanatory Text & Submit Button -->
                  <div class="pt-2">
                    <p class="text-[11px] text-slate-500 mb-3">
                      This form opens your email app with your message ready to send.
                    </p>
                    <button
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full py-3.5 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-sm shadow-md transition-colors disabled:opacity-50 focus:outline-hidden focus:ring-2 focus:ring-sky-500 cursor-pointer"
                    >
                      <span>Open Email App to Send</span>
                    </button>
                  </div>

                </form>
              </div>
            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- FOOTER SECTION -->
    <footer class="bg-slate-900 text-slate-400 text-xs border-t border-slate-800 py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          
          <!-- Column 1: Brand Info -->
          <div class="space-y-3 md:col-span-2">
            <div class="flex items-center gap-2 text-white font-bold text-base">
              <div class="size-7 rounded-lg bg-(--brand) text-white flex items-center justify-center">
                <UIcon name="i-lucide-sun" class="size-4 text-amber-300" />
              </div>
              <span>{{ title }}</span>
            </div>
            <p class="text-slate-400 text-xs max-w-sm leading-relaxed">
              Licensed solar energy company based in Fresno, CA. Providing residential solar power coordination, battery backup storage support, and utility interconnection assistance.
            </p>
            <p class="text-slate-500 text-[11px]">
              {{ addressStr }} • {{ phone }}
            </p>
          </div>

          <!-- Column 2: Navigation Links -->
          <div class="space-y-2">
            <p class="text-white font-bold text-xs uppercase tracking-wider">Quick Navigation</p>
            <ul class="space-y-1.5">
              <li><a href="#about" class="hover:text-white transition-colors">About Lifestyle Energy</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Solar & Battery Services</a></li>
              <li><a href="#highlights" class="hover:text-white transition-colors">Company Highlights</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Installation Photos</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
            </ul>
          </div>

          <!-- Column 3: Contact & Hours -->
          <div class="space-y-2">
            <p class="text-white font-bold text-xs uppercase tracking-wider">Office Hours</p>
            <p class="text-slate-300">Mon, Tue, Wed, Fri: 8:00 AM – 5:00 PM</p>
            <p class="text-slate-500">Thu, Sat, Sun: Closed</p>
            <p class="pt-2 text-slate-300">Phone: <a :href="`tel:${phoneClean}`" class="text-sky-400 hover:underline">{{ phone }}</a></p>
          </div>

        </div>

        <!-- Copyright Line -->
        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-[11px] text-slate-500">
          <p>© {{ currentYear }} {{ title }}. All rights reserved.</p>
          <p>4525 W Shaw Ave, Fresno, CA 93722</p>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 shadow-lg pb-[calc(0.75rem+env(safe-area-inset-bottom))]">
      <div class="grid grid-cols-2 gap-3">
        <a
          :href="`tel:${phoneClean}`"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) text-white font-bold text-sm shadow-xs text-center"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Now</span>
        </a>
        <a
          :href="mapLink"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-900 text-white font-bold text-sm text-center"
        >
          <UIcon name="i-lucide-navigation" class="size-4" />
          <span>Directions</span>
        </a>
      </div>
    </div>

  </div>
</template>
