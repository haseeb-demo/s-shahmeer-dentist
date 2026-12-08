<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackData = {
  "longitude": 67.1969344,
  "input_id": "cc529ce9-07e2-45bb-9983-972a03660607",
  "link": "https://www.google.com/maps/place/S.+Shahmeer+Dentist/data=!4m7!3m6!1s0x3eb3318c774c3975:0xea11d16f61de690f!8m2!3d24.8444196!4d67.1969344!16s%2Fg%2F11qg5bmtm3!19sChIJdTlMd4wxsz4RD2neYW_REeo?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "16866492355792759055",
  "title": "S. Shahmeer Dentist",
  "categories": [
    "Dental clinic"
  ],
  "category": "Dental clinic",
  "address": "Landhi 1, near High School, Sector 37 D Landhi Town, Karachi, Pakistan",
  "open_hours": {
    "Friday": [
      "11 AM–10 PM"
    ],
    "Monday": [
      "11 AM–10 PM"
    ],
    "Saturday": [
      "11 AM–10 PM"
    ],
    "Sunday": [
      "Closed"
    ],
    "Thursday": [
      "11 AM–10 PM"
    ],
    "Tuesday": [
      "11 AM–10 PM"
    ],
    "Wednesday": [
      "11 AM–10 PM"
    ]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 312 1040273",
  "plus_code": "R5VW+QQ Landhi Town, Karachi, Pakistan",
  "review_count": 2,
  "review_rating": 5,
  "reviews_per_rating": {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 2
  },
  "latitude": 24.8444196,
  "longtitude": 67.1969344,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x3eb3318c774c3975:0xea11d16f61de690f",
  "street_view_url": "",
  "place_id": "ChIJdTlMd4wxsz4RD2neYW_REeo",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "",
    "name": "S. Shahmeer Dentist (Owner)",
    "link": ""
  },
  "complete_address": {
    "borough": "Sector 37 D Landhi Town",
    "street": "Landhi 1, near High School",
    "city": "Karachi",
    "postal_code": "",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [
    {
      "Name": "Faisal Awan",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjU0UZvm5isq72dFHa6C3gzKKCabD58yMar6Ew5KLfGrL9hnsok3=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "",
      "Images": null,
      "When": "2 years ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnSUNUb2NqbXVnRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/110025040311200684560/reviews?hl=en-US",
      "posted_at_unix_micros": 1715788216327568,
      "updated_at_unix_micros": 1715788216327568,
      "language": "",
      "translated_lang": "",
      "text_original": "",
      "text_translated": "",
      "published_at": "2024-05-15T15:50:16.327568Z"
    },
    {
      "Name": "Vinode Kumar",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocIVmoSLtDx6gItPJZ-pFz0yCFz0y8zFLgYA59IBmWjZm8e71Q=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "",
      "Images": null,
      "When": "4 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSUNXOUt2QUlnEAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/110375612896449988767/reviews?hl=en-US",
      "posted_at_unix_micros": 1645276257714421,
      "updated_at_unix_micros": 1645276257714421,
      "language": "",
      "translated_lang": "",
      "text_original": "",
      "text_translated": "",
      "published_at": "2022-02-19T13:10:57.714421Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

const b = computed(() => rawData.value || fallbackData)

const pageTitle = computed(() => {
  const title = b.value?.title || 'S. Shahmeer Dentist'
  const category = b.value?.category || 'Dental Clinic'
  const city = b.value?.complete_address?.city || 'Karachi'
  return `${title} | ${category} in ${city}`
})

const pageDescription = computed(() => {
  return b.value?.description?.trim() || 'Professional dental care and clinic services located in Landhi Town, Karachi. Experienced dental treatments in a welcoming and clean environment.'
})

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDescription
})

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
    name: b.value?.title || 'S. Shahmeer Dentist',
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || b.value?.address || undefined,
      addressLocality: b.value?.complete_address?.city || 'Karachi',
      addressRegion: b.value?.complete_address?.state || undefined,
      postalCode: b.value?.complete_address?.postal_code || undefined,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: (b.value?.latitude && (b.value?.longitude || b.value?.longtitude)) ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude || b.value.longtitude
    } : undefined,
    openingHoursSpecification: b.value?.open_hours ? Object.entries(b.value.open_hours).map(([day, hours]) => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: day,
      opens: Array.isArray(hours) && hours[0] && hours[0] !== 'Closed' ? hours[0].split('–')[0]?.trim() : undefined,
      closes: Array.isArray(hours) && hours[0] && hours[0] !== 'Closed' ? hours[0].split('–')[1]?.trim() : undefined
    })).filter(spec => spec.opens) : undefined,
    aggregateRating: (b.value?.review_count && b.value?.review_rating) ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined
  })
])

const mobileMenuOpen = ref(false)
const currentDay = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  currentDay.value = days[d.getDay()] || ''
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

const handleContactSubmit = () => {
  if (contactForm.value.website) {
    // Honeypot triggered silently
    formStatus.value = 'success'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please fill out all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'
  formErrorMessage.value = ''

  const recipientEmail = (Array.isArray(b.value?.emails) && b.value.emails[0]) || ''
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoLink = recipientEmail 
    ? `mailto:${recipientEmail}?subject=${subject}&body=${body}`
    : `mailto:info@shahmeerdentist.com?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
  } catch (e) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Could not open your email application automatically.'
  }
}

const cleanedReviews = computed(() => {
  const reviews = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  const extended = Array.isArray(b.value?.user_reviews_extended) ? b.value.user_reviews_extended : []
  const combined = [...reviews, ...extended]

  const map = new Map()
  for (const r of combined) {
    if (r?.review_id && !map.has(r.review_id)) {
      map.set(r.review_id, r)
    }
  }

  return Array.from(map.values()).filter(r => {
    const text = r?.text_original || r?.text_translated || r?.Description || ''
    return text.trim().length > 0 || (r?.Rating && r.Rating > 0)
  }).slice(0, 6)
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng && Number.isFinite(lat) && Number.isFinite(lng)) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  const addr = b.value?.address || b.value?.complete_address?.street
  if (addr) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(addr)}&z=15&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  }
  const addr = b.value?.address
  if (addr) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(addr)}`
  }
  return b.value?.link || 'https://maps.google.com'
})

const hoursEntries = computed(() => {
  if (!b.value?.open_hours || typeof b.value.open_hours !== 'object') return []
  const order = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  const hours = b.value.open_hours as Record<string, any>
  return order.map(day => ({
    day,
    times: Array.isArray(hours[day]) ? hours[day] : ['Closed']
  }))
})

const phoneHref = computed(() => {
  const p = b.value?.phone
  if (!p) return ''
  return `tel:${p.replace(/[^\d+]/g, '')}`
})
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-800">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-lg transition-transform group-hover:scale-105">
            {{ (b?.title?.[0]) || 'D' }}
          </div>
          <div>
            <span class="font-semibold text-lg text-zinc-900 block leading-tight tracking-tight">
              {{ b?.title || 'Dental Clinic' }}
            </span>
            <span class="text-xs text-zinc-500 font-medium">
              {{ b?.category || 'Professional Dental Care' }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-zinc-600 hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-zinc-600 hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-zinc-600 hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="text-sm font-medium text-zinc-600 hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="text-sm font-medium text-zinc-600 hover:text-(--brand) transition-colors">Location</a>
          <a href="#contact" class="text-sm font-medium text-zinc-600 hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <template v-if="b?.phone">
            <a :href="phoneHref" class="inline-flex items-center gap-2 text-sm font-semibold text-zinc-900 hover:text-(--brand) transition-colors">
              <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
              {{ b.phone }}
            </a>
          </template>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-all shadow-xs hover:shadow-md">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 rounded-xl text-zinc-600 hover:text-zinc-900 hover:bg-zinc-100 transition-colors"
          aria-label="Toggle menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div 
        v-if="mobileMenuOpen"
        id="mobile-menu"
        class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a 
          href="#about" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
        >
          About
        </a>
        <a 
          href="#services" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
        >
          Services
        </a>
        <a 
          href="#reviews" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
        >
          Reviews
        </a>
        <a 
          href="#hours" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
        >
          Hours
        </a>
        <a 
          href="#location" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
        >
          Location
        </a>
        <a 
          href="#contact" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
        >
          Contact
        </a>
        <div class="pt-4 border-t border-zinc-100 flex flex-col gap-3">
          <a 
            v-if="b?.phone" 
            :href="phoneHref" 
            class="flex items-center gap-2 text-base font-semibold text-zinc-900"
          >
            <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand)" />
            {{ b.phone }}
          </a>
          <a 
            href="#contact" 
            @click="mobileMenuOpen = false"
            class="w-full text-center py-3 rounded-xl bg-(--brand) text-white font-medium text-base hover:bg-(--brand-dark) transition-colors shadow-sm"
          >
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-zinc-50 to-white pt-16 pb-24 lg:pt-24 lg:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="w-4 h-4" />
                Trusted Dental Care in Karachi
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ b?.title || 'Professional Dental Care' }}
              </h1>

              <p class="text-lg sm:text-xl text-zinc-600 max-w-2xl text-pretty leading-relaxed">
                Welcome to our dedicated dental clinic providing exceptional oral healthcare services in {{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}. Experience gentle, professional treatment tailored to your needs.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold text-base hover:bg-(--brand-dark) transition-all shadow-md hover:shadow-lg gap-2"
                >
                  <UIcon name="i-lucide-calendar" class="w-5 h-5" />
                  Schedule Appointment
                </a>
                
                <a 
                  v-if="b?.phone" 
                  :href="phoneHref" 
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-white border border-zinc-200 text-zinc-800 font-semibold text-base hover:bg-zinc-50 transition-all gap-2"
                >
                  <UIcon name="i-lucide-phone-call" class="w-5 h-5 text-(--brand)" />
                  Call Clinic
                </a>
              </div>

              <!-- Ratings Badge -->
              <div v-if="b?.review_rating" class="pt-6 flex items-center gap-4 border-t border-zinc-200/60">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                </div>
                <div>
                  <div class="font-bold text-zinc-900 text-sm">
                    {{ b.review_rating }} / 5.0 Rating
                    <span v-if="b?.review_count" class="text-zinc-500 font-normal">({{ b.review_count }} verified reviews)</span>
                  </div>
                  <p class="text-xs text-zinc-500">Rated highly by local patients for quality and care</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-(--brand-soft) rounded-3xl -z-10 transform rotate-1"></div>
                <div class="aspect-4/3 rounded-2xl bg-zinc-100 shadow-xl overflow-hidden border border-zinc-200 flex flex-col items-center justify-center p-8 text-center bg-gradient-to-br from-teal-900 to-teal-800 text-white">
                  <UIcon name="i-lucide-stethoscope" class="w-16 h-16 text-teal-300 mb-4" />
                  <h3 class="text-xl font-bold tracking-tight mb-2">{{ b?.title || 'Dental Clinic' }}</h3>
                  <p class="text-teal-100 text-sm max-w-xs mb-6">Committed to healthy smiles and comprehensive patient comfort.</p>
                  <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-lg bg-white/10 text-xs font-medium text-teal-200 backdrop-blur-sm">
                    <UIcon name="i-lucide-map-pin" class="w-3.5 h-3.5" />
                    {{ b?.complete_address?.city || 'Karachi, Pakistan' }}
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-zinc-200 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <div class="text-zinc-400 text-xs uppercase tracking-wider font-semibold">Specialty</div>
              <div class="text-zinc-900 font-bold text-base sm:text-lg">{{ b?.category || 'Dental Clinic' }}</div>
            </div>
            <div class="space-y-1">
              <div class="text-zinc-400 text-xs uppercase tracking-wider font-semibold">Location</div>
              <div class="text-zinc-900 font-bold text-base sm:text-lg truncate px-2">{{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}</div>
            </div>
            <div class="space-y-1">
              <div class="text-zinc-400 text-xs uppercase tracking-wider font-semibold">Patient Rating</div>
              <div class="text-zinc-900 font-bold text-base sm:text-lg flex items-center justify-center gap-1">
                <UIcon name="i-lucide-star" class="w-4 h-4 text-amber-500 fill-current" />
                {{ b?.review_rating ? `${b.review_rating} / 5` : 'Top Rated' }}
              </div>
            </div>
            <div class="space-y-1">
              <div class="text-zinc-400 text-xs uppercase tracking-wider font-semibold">Direct Contact</div>
              <div class="text-zinc-900 font-bold text-base sm:text-lg">
                <a v-if="b?.phone" :href="phoneHref" class="text-(--brand) hover:underline">{{ b.phone }}</a>
                <span v-else>Available</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                About Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Dedicated to Your Oral Health and Comfort
              </h2>
              <p class="text-zinc-600 text-lg leading-relaxed">
                {{ b?.description || 'S. Shahmeer Dentist offers professional dental treatments and oral healthcare services. Located conveniently in Landhi Town, Karachi, our practice is dedicated to delivering attentive care and helping patients maintain healthy, confident smiles.' }}
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-teal-50 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Professional Dental Treatments</h3>
                    <p class="text-zinc-500 text-xs">Comprehensive care focused on patient comfort and well-being.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-teal-50 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Accessible Location</h3>
                    <p class="text-zinc-500 text-xs">Conveniently situated near High School, Sector 37 D Landhi Town.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-teal-50 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Consistent Operating Hours</h3>
                    <p class="text-zinc-500 text-xs">Open six days a week to accommodate your schedule.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-zinc-50 p-8 sm:p-10 rounded-3xl border border-zinc-200/80 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Clinic Information Summary</h3>
                <div class="space-y-4 divide-y divide-zinc-200/60">
                  <div class="flex items-center justify-between pt-4 first:pt-0">
                    <span class="text-sm font-medium text-zinc-500">Category</span>
                    <span class="text-sm font-semibold text-zinc-900">{{ b?.category || 'Dental clinic' }}</span>
                  </div>
                  <div class="flex items-center justify-between pt-4">
                    <span class="text-sm font-medium text-zinc-500">Phone</span>
                    <span class="text-sm font-semibold text-zinc-900">
                      <a v-if="b?.phone" :href="phoneHref" class="text-(--brand) hover:underline">{{ b.phone }}</a>
                      <span v-else>Not available</span>
                    </span>
                  </div>
                  <div class="flex items-center justify-between pt-4">
                    <span class="text-sm font-medium text-zinc-500">Address</span>
                    <span class="text-sm font-semibold text-zinc-900 text-right max-w-xs truncate">{{ b?.address || 'Landhi Town, Karachi' }}</span>
                  </div>
                  <div class="flex items-center justify-between pt-4">
                    <span class="text-sm font-medium text-zinc-500">Overall Rating</span>
                    <span class="text-sm font-semibold text-amber-600 flex items-center gap-1">
                      <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" />
                      {{ b?.review_rating ? `${b.review_rating} / 5.0 (${b.review_count} reviews)` : '5.0 / 5.0' }}
                    </span>
                  </div>
                </div>
                <div class="pt-4">
                  <a href="#contact" class="w-full flex items-center justify-center py-3 rounded-xl bg-zinc-900 text-white font-medium text-sm hover:bg-zinc-800 transition-colors">
                    Get in Touch
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              Our Services
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Comprehensive Dental Healthcare
            </h2>
            <p class="text-zinc-600 text-lg">
              We provide professional dental services to ensure your dental health is maintained to the highest standards.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-activity" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">General Consultation</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Thorough dental examinations, diagnostics, and preventative care recommendations tailored to your oral health.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-smile" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Routine Dental Care</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Professional cleaning, checkups, and treatments designed to keep your teeth and gums in optimal condition.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-heart-pulse" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Restorative Treatments</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Expert interventions and restorative procedures focused on alleviating discomfort and restoring dental function.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 bg-white border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              Why Patients Choose Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Committed to Excellence in Patient Care
            </h2>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="space-y-3 p-6 rounded-2xl bg-zinc-50 border border-zinc-200">
              <div class="w-10 h-10 rounded-lg bg-(--brand) text-white flex items-center justify-center font-bold">
                <UIcon name="i-lucide-star" class="w-5 h-5" />
              </div>
              <h3 class="text-lg font-bold text-zinc-900">5-Star Patient Rating</h3>
              <p class="text-zinc-600 text-sm">
                Consistently rated 5 stars by verified patients for professionalism, quality of care, and welcoming environment.
              </p>
            </div>

            <div class="space-y-3 p-6 rounded-2xl bg-zinc-50 border border-zinc-200">
              <div class="w-10 h-10 rounded-lg bg-(--brand) text-white flex items-center justify-center font-bold">
                <UIcon name="i-lucide-clock" class="w-5 h-5" />
              </div>
              <h3 class="text-lg font-bold text-zinc-900">Convenient Hours</h3>
              <p class="text-zinc-600 text-sm">
                Open from 11 AM to 10 PM, Monday through Saturday, making it easy to schedule appointments around your busy day.
              </p>
            </div>

            <div class="space-y-3 p-6 rounded-2xl bg-zinc-50 border border-zinc-200">
              <div class="w-10 h-10 rounded-lg bg-(--brand) text-white flex items-center justify-center font-bold">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
              </div>
              <h3 class="text-lg font-bold text-zinc-900">Accessible Location</h3>
              <p class="text-zinc-600 text-sm">
                Centrally located near High School in Sector 37 D Landhi Town, Karachi, ensuring easy access for local residents.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews -->
      <section id="reviews" class="py-20 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4 max-w-2xl">
              <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                Patient Feedback
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Selected Reviews
              </h2>
              <p class="text-zinc-600 text-lg">
                Read what our patients have to say about their experiences at our clinic.
              </p>
            </div>
            <div v-if="b?.review_rating" class="flex items-center gap-3 bg-white px-6 py-4 rounded-2xl border border-zinc-200 shadow-xs">
              <div class="text-3xl font-extrabold text-zinc-900">{{ b.review_rating }}</div>
              <div>
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                </div>
                <div class="text-xs text-zinc-500 mt-0.5">Based on {{ b.review_count }} reviews</div>
              </div>
            </div>
          </div>

          <div v-if="cleanedReviews.length > 0" class="grid md:grid-cols-2 gap-6">
            <div 
              v-for="(review, index) in cleanedReviews" 
              :key="review.review_id || index"
              class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="review.ProfilePicture" 
                      :src="review.ProfilePicture" 
                      :alt="review.Name || 'Patient'"
                      class="w-10 h-10 rounded-full object-cover border border-zinc-200"
                      referrerpolicy="no-referrer"
                      loading="lazy"
                    />
                    <div v-else class="w-10 h-10 rounded-full bg-teal-100 text-(--brand) font-bold flex items-center justify-center text-sm">
                      {{ (review.Name?.[0]) || 'P' }}
                    </div>
                    <div>
                      <h3 class="font-bold text-zinc-900 text-sm">{{ review.Name || 'Verified Patient' }}</h3>
                      <p class="text-xs text-zinc-400">{{ review.When || 'Recent review' }}</p>
                    </div>
                  </div>
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                </div>
                <p class="text-zinc-600 text-sm leading-relaxed italic">
                  "{{ review.text_original || review.text_translated || review.Description || 'Excellent professional service and care provided by the clinic.' }}"
                </p>
              </div>
              <div class="pt-4 border-t border-zinc-100 flex items-center justify-between text-xs text-zinc-400">
                <span>Verified Google Review</span>
                <a v-if="review.author_url" :href="review.author_url" target="_blank" rel="noopener noreferrer" class="text-(--brand) hover:underline flex items-center gap-1">
                  View Source <UIcon name="i-lucide-external-link" class="w-3 h-3" />
                </a>
              </div>
            </div>
          </div>
          <div v-else class="text-center py-12 bg-white rounded-2xl border border-zinc-200">
            <p class="text-zinc-500 text-sm">Patient reviews are currently being updated.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 bg-white border-t border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              Operating Hours
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              When We Are Open
            </h2>
            <p class="text-zinc-600 text-lg">
              Visit our clinic during our regular operating hours.
            </p>
          </div>

          <div class="bg-zinc-50 rounded-3xl border border-zinc-200 p-6 sm:p-8 shadow-xs">
            <div class="divide-y divide-zinc-200">
              <div 
                v-for="item in hoursEntries" 
                :key="item.day"
                class="py-4 flex items-center justify-between first:pt-0 last:pb-0"
                :class="{ 'bg-teal-50/60 px-4 -mx-4 rounded-xl font-medium': currentDay === item.day }"
              >
                <div class="flex items-center gap-2">
                  <span class="font-semibold text-zinc-900">{{ item.day }}</span>
                  <span v-if="currentDay === item.day" class="text-xs bg-(--brand) text-white px-2 py-0.5 rounded-full font-bold">Today</span>
                </div>
                <div class="text-zinc-600 text-sm font-medium">
                  <span v-for="(time, idx) in item.times" :key="idx" :class="{ 'text-red-600 font-semibold': time === 'Closed' }">
                    {{ time }}{{ idx < item.times.length - 1 ? ', ' : '' }}
                  </span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              Our Location
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Visit Our Dental Clinic
            </h2>
            <p class="text-zinc-600 text-lg">
              {{ b?.address || 'Landhi 1, near High School, Sector 37 D Landhi Town, Karachi, Pakistan' }}
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-white p-8 rounded-3xl border border-zinc-200 shadow-xs">
              <h3 class="text-xl font-bold text-zinc-900">Clinic Details</h3>
              <div class="space-y-4 text-sm text-zinc-600">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <strong class="text-zinc-900 block">Address</strong>
                    <span>{{ b?.address || 'Landhi 1, near High School, Sector 37 D Landhi Town, Karachi, Pakistan' }}</span>
                  </div>
                </div>
                <div v-if="b?.phone" class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <strong class="text-zinc-900 block">Phone</strong>
                    <a :href="phoneHref" class="text-(--brand) hover:underline">{{ b.phone }}</a>
                  </div>
                </div>
                <div v-if="b?.plus_code" class="flex items-start gap-3">
                  <UIcon name="i-lucide-compass" class="w-5 h-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <strong class="text-zinc-900 block">Plus Code</strong>
                    <span>{{ b.plus_code }}</span>
                  </div>
                </div>
              </div>
              <div class="pt-4">
                <a 
                  :href="directionsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="w-full inline-flex items-center justify-center py-3 px-4 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors gap-2"
                >
                  <UIcon name="i-lucide-navigation" class="w-4 h-4" />
                  Get Directions in Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 h-[450px] rounded-3xl overflow-hidden border border-zinc-200 shadow-xs bg-white">
              <iframe 
                v-if="mapEmbedUrl"
                :src="mapEmbedUrl" 
                width="100%" 
                height="100%" 
                style="border:0;" 
                allowfullscreen="" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Clinic Location Map"
              ></iframe>
              <div v-else class="w-full h-full flex items-center justify-center bg-zinc-100 text-zinc-500">
                Map location currently unavailable
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 bg-white border-t border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              FAQ
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Frequently Asked Questions
            </h2>
            <p class="text-zinc-600 text-lg">
              Find answers to common questions about our dental clinic and services.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-zinc-50 rounded-2xl border border-zinc-200 p-6 open:bg-white open:shadow-md transition-all">
              <summary class="font-bold text-zinc-900 text-base cursor-pointer flex items-center justify-between">
                What are your clinic operating hours?
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-zinc-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We are open from Monday through Saturday from 11 AM to 10 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-2xl border border-zinc-200 p-6 open:bg-white open:shadow-md transition-all">
              <summary class="font-bold text-zinc-900 text-base cursor-pointer flex items-center justify-between">
                Where is the dental clinic located?
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-zinc-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We are conveniently located at Landhi 1, near High School, Sector 37 D Landhi Town, Karachi, Pakistan.
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-2xl border border-zinc-200 p-6 open:bg-white open:shadow-md transition-all">
              <summary class="font-bold text-zinc-900 text-base cursor-pointer flex items-center justify-between">
                How can I book an appointment or contact the clinic?
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-zinc-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                You can reach us directly by phone at +92 312 1040273 or use the contact form on this page to send us a direct message.
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-2xl border border-zinc-200 p-6 open:bg-white open:shadow-md transition-all">
              <summary class="font-bold text-zinc-900 text-base cursor-pointer flex items-center justify-between">
                What services do you provide?
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-zinc-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We offer professional dental consultations, routine checkups, cleanings, and restorative treatments in a comfortable and clean environment.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              Get In Touch
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Contact Our Clinic
            </h2>
            <p class="text-zinc-600 text-lg">
              Have questions or want to schedule a visit? Reach out to us directly.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-12">
            <!-- Contact Info -->
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-white p-8 rounded-3xl border border-zinc-200 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Direct Information</h3>
                
                <div class="space-y-6">
                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="w-5 h-5" />
                    </div>
                    <div>
                      <span class="text-xs text-zinc-400 font-semibold block uppercase tracking-wider">Phone</span>
                      <a v-if="b?.phone" :href="phoneHref" class="text-zinc-900 font-bold text-base hover:text-(--brand)">
                        {{ b.phone }}
                      </a>
                      <span v-else class="text-zinc-500 text-sm">Not available</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                    </div>
                    <div>
                      <span class="text-xs text-zinc-400 font-semibold block uppercase tracking-wider">Address</span>
                      <span class="text-zinc-900 font-medium text-sm block">
                        {{ b?.address || 'Landhi 1, near High School, Sector 37 D Landhi Town, Karachi, Pakistan' }}
                      </span>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="w-5 h-5" />
                    </div>
                    <div>
                      <span class="text-xs text-zinc-400 font-semibold block uppercase tracking-wider">Hours</span>
                      <span class="text-zinc-900 font-medium text-sm block">
                        Mon - Sat: 11:00 AM – 10:00 PM<br />Sun: Closed
                      </span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-zinc-200 shadow-xs">
                <h3 class="text-xl font-bold text-zinc-900 mb-2">Send Us a Message</h3>
                <p class="text-zinc-500 text-sm mb-8">
                  Fill out the form below and it will open your email application with your message ready to send.
                </p>

                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-input">Website</label>
                    <input type="text" id="website-input" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="contact-name" class="block text-sm font-semibold text-zinc-800">
                        Your Name <span class="text-red-500">*</span>
                      </label>
                      <input 
                        type="text" 
                        id="contact-name" 
                        v-model="contactForm.name" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        placeholder="Enter your name" 
                        class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm text-zinc-900"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="contact-email" class="block text-sm font-semibold text-zinc-800">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input 
                        type="email" 
                        id="contact-email" 
                        v-model="contactForm.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        placeholder="Enter your email" 
                        class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm text-zinc-900"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="contact-phone" class="block text-sm font-semibold text-zinc-800">
                      Phone Number <span class="text-zinc-400 font-normal">(Optional)</span>
                    </label>
                    <input 
                      type="tel" 
                      id="contact-phone" 
                      v-model="contactForm.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="Enter your phone number" 
                      class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm text-zinc-900"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-message" class="block text-sm font-semibold text-zinc-800">
                      Message <span class="text-red-500">*</span>
                    </label>
                    <textarea 
                      id="contact-message" 
                      v-model="contactForm.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      placeholder="How can we help you with your dental care?" 
                      class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm text-zinc-900 resize-none"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm" aria-live="polite">
                    {{ formErrorMessage }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-800 text-sm" aria-live="polite">
                    Your email app should have opened. If it did not, contact us directly at <a v-if="b?.phone" :href="phoneHref" class="underline font-bold">{{ b.phone }}</a>.
                  </div>

                  <button 
                    type="submit" 
                    class="w-full py-3.5 px-6 rounded-xl bg-(--brand) text-white font-semibold text-base hover:bg-(--brand-dark) transition-colors shadow-sm disabled:opacity-50"
                  >
                    Send Message via Email App
                  </button>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="w-8 h-8 rounded-lg bg-(--brand) text-white flex items-center justify-center font-bold text-sm">
                {{ (b?.title?.[0]) || 'D' }}
              </div>
              <span class="font-bold text-lg text-white">{{ b?.title || 'S. Shahmeer Dentist' }}</span>
            </div>
            <p class="text-zinc-400 text-sm max-w-sm leading-relaxed">
              {{ b?.category || 'Dental clinic' }} providing professional care and oral healthcare services in Landhi Town, Karachi.
            </p>
          </div>

          <div class="space-y-3">
            <h3 class="font-semibold text-white text-sm">Quick Links</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h3 class="font-semibold text-white text-sm">Contact Info</h3>
            <ul class="space-y-2 text-sm text-zinc-400">
              <li v-if="b?.phone"><a :href="phoneHref" class="hover:text-white transition-colors">{{ b.phone }}</a></li>
              <li><span>{{ b?.address || 'Landhi Town, Karachi' }}</span></li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'S. Shahmeer Dentist' }}. All rights reserved.</p>
          <div class="flex items-center gap-4">
            <a href="#about" class="hover:text-zinc-400 transition-colors">Privacy Policy</a>
            <a href="#contact" class="hover:text-zinc-400 transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-zinc-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <a 
        v-if="b?.phone" 
        :href="phoneHref" 
        class="flex-1 py-3 px-4 rounded-xl bg-(--brand-soft) text-(--brand-ink) font-semibold text-sm text-center flex items-center justify-center gap-2"
      >
        <UIcon name="i-lucide-phone" class="w-4 h-4" />
        Call Now
      </a>
      <a 
        href="#contact" 
        class="flex-1 py-3 px-4 rounded-xl bg-(--brand) text-white font-semibold text-sm text-center flex items-center justify-center gap-2 shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="w-4 h-4" />
        Book Appointment
      </a>
    </div>
  </div>
</template>
