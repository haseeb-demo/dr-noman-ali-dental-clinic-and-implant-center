<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth for business data
const b = computed(() => live.value || {
  longitude: 67.1620673,
  title: "DR NOMAN ALI DENTAL CLINIC AND IMPLANT CENTER",
  categories: ["Dental clinic", "Cosmetic dentist", "Dental implants provider", "Orthodontist"],
  category: "Dental clinic",
  address: "MC 177 Street 5, Karachi, Asifabad Green Town Shah Faisal Colony, Shah Faisal Town, 75230, Pakistan",
  open_hours: {
    Friday: ["4–11 PM"],
    Monday: ["4–11 PM"],
    Saturday: ["4–11 PM"],
    Sunday: ["4–11 PM"],
    Thursday: ["4–11 PM"],
    Tuesday: ["4–11 PM"],
    Wednesday: ["4–11 PM"]
  },
  phone: "+92 313 0220931",
  review_count: 60,
  review_rating: 4.8,
  reviews_per_rating: { "1": 3, "2": 0, "3": 0, "4": 1, "5": 56 },
  latitude: 24.8849317,
  longtitude: 67.1620673,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfuGbQ10brSuVveKOwJLxhfN3GLhUr7OG2_WW3FzbdLzIoWY03m-12HcoA7Sg8vxkQ_RqBGErYMOg8XzUDXKhfJHwFlbE24xr8P8NOX5NWU3e_PCSqL-3uSRKTPZqYgdu3vRlrI=w408-h541-k-no",
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "Green Town Asifabad Green Town Shah Faisal Colony",
    street: "MC 177 Street 5, Karachi",
    city: "Shah Faisal Town",
    postal_code: "75230",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Saniya Arif",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJaG36_H8E3VgWr4tgbizVdYx09zlaP9aq0mny9CXxNzM93Eg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Best doctor and very cooperative doctor and we are very satisfied with this doctor",
      published_at: "2026-11-23T16:18:52.501258Z"
    },
    {
      Name: "Haroon Ilyas",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKZ29jl414G9R49ZeAPPs2SXIRCmLB3wz9--izj4dK4thKP=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Excellent services. Had scaling polishing and teeth whitening from Dr Noman, pain free experience and extremely satisfied with my smile now.",
      published_at: "2023-10-21T10:16:39.498849Z"
    },
    {
      Name: "Mr Usama",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWqrcCSzMWrIjj8HgTLWVEXDIdLBusDywzsUCcfol7JS34tOEM=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Excellent environment. Had my dental implant done, Best dentist in karachi Satisfied 😊",
      published_at: "2024-07-25T10:46:08.703331Z"
    },
    {
      Name: "Salma Zubair",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJBOv8sxX9E4BEVCpt77KNYqWSQHMdQv5865xZhYTbkBiLeLw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Dr Noman has really gone above and beyond as a provider of excellent dental service. I have never had the attention to detail professionalism and customer service from any other dental provider.",
      published_at: "2020-03-20T11:18:15.575943Z"
    }
  ]
})

// SEO & Metadata
const siteTitle = computed(() => `${b.value?.title || 'Dental Clinic'} | ${b.value?.category || 'Dental Care'} in ${b.value?.complete_address?.city || 'Karachi'}`)
const siteDescription = computed(() => `Professional dental care, cosmetic dentistry, implants, and orthodontics at ${b.value?.title || 'our clinic'}. Highly rated by patients in ${b.value?.complete_address?.city || 'Karachi'}.`)

useSeoMeta({
  title: siteTitle,
  description: siteDescription,
  ogTitle: siteTitle,
  ogDescription: siteDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: siteTitle,
  twitterDescription: siteDescription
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
  defineWebPage({
    name: siteTitle
  }),
  defineWebSite({
    name: b.value?.title || 'Dental Clinic'
  }),
  defineLocalBusiness({
    name: b.value?.title,
    image: b.value?.thumbnail,
    telephone: b.value?.phone,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.borough,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    priceRange: '$$',
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, times]) => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: day,
      opens: (Array.isArray(times) && times[0] ? times[0].split('–')[0] : '16:00'),
      closes: (Array.isArray(times) && times[0] ? times[0].split('–')[1] : '23:00')
    })),
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  })
])

// Mobile Menu State
const mobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Current Day Highlight
const todayName = ref('')
onMounted(() => {
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    todayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = days[new Date().getDay()]
  }
})

// Contact Form State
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
    // Honeypot triggered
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

  if (name.length > 100 || email.length > 254 || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMessage.value = 'One or more fields exceed maximum length restrictions.'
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

  const recipient = (b.value?.emails && b.value.emails[0]) ? b.value.emails[0] : 'drnomanali@example.com'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone || 'Not provided'}\n\nMessage:\n${message}`)

  try {
    window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMessage.value = 'Unable to launch your email app. Please contact us directly.'
  }
}

// Helpers
const cleanText = (val: unknown) => (typeof val === 'string' ? val.trim() : '')
const safeArr = <T>(val: unknown): T[] => (Array.isArray(val) ? val as T[] : [])
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-teal-700 focus:text-white focus:rounded-md focus:shadow-lg">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-teal-50 flex items-center justify-center text-teal-700 font-bold text-lg border border-teal-100 group-hover:bg-teal-100 transition-colors">
            <UIcon name="i-lucide-stethoscope" class="size-5" />
          </div>
          <div>
            <span class="font-bold text-neutral-900 text-sm sm:text-base tracking-tight block max-w-xs sm:max-w-sm truncate">
              {{ b?.title || 'Dental Clinic' }}
            </span>
            <span class="text-xs text-neutral-500 block font-medium">
              {{ b?.category || 'Professional Dental Care' }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-teal-700 transition-colors">About</a>
          <a href="#services" class="hover:text-teal-700 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-teal-700 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-teal-700 transition-colors">Hours</a>
          <a href="#location" class="hover:text-teal-700 transition-colors">Location</a>
          <a href="#faq" class="hover:text-teal-700 transition-colors">FAQ</a>
        </nav>

        <!-- Header CTAs -->
        <div class="hidden sm:flex items-center gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`">
            <UButton icon="i-lucide-phone" color="neutral" variant="outline" size="sm" class="rounded-xl">
              {{ b.phone }}
            </UButton>
          </a>
          <a href="#contact">
            <UButton icon="i-lucide-calendar" size="sm" class="rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
              Book Appointment
            </UButton>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          type="button" 
          class="md:hidden p-2 rounded-xl text-neutral-700 hover:bg-neutral-100 transition-colors"
          @click="toggleMobileMenu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden border-b border-neutral-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a 
          href="#about" 
          class="block py-2 text-neutral-700 font-medium hover:text-teal-700"
          @click="closeMobileMenu"
        >
          About
        </a>
        <a 
          href="#services" 
          class="block py-2 text-neutral-700 font-medium hover:text-teal-700"
          @click="closeMobileMenu"
        >
          Services
        </a>
        <a 
          href="#reviews" 
          class="block py-2 text-neutral-700 font-medium hover:text-teal-700"
          @click="closeMobileMenu"
        >
          Reviews
        </a>
        <a 
          href="#hours" 
          class="block py-2 text-neutral-700 font-medium hover:text-teal-700"
          @click="closeMobileMenu"
        >
          Hours
        </a>
        <a 
          href="#location" 
          class="block py-2 text-neutral-700 font-medium hover:text-teal-700"
          @click="closeMobileMenu"
        >
          Location
        </a>
        <a 
          href="#faq" 
          class="block py-2 text-neutral-700 font-medium hover:text-teal-700"
          @click="closeMobileMenu"
        >
          FAQ
        </a>
        <div class="pt-2 flex flex-col gap-2">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="w-full">
            <UButton icon="i-lucide-phone" color="neutral" variant="outline" block class="rounded-xl justify-center">
              {{ b.phone }}
            </UButton>
          </a>
          <a href="#contact" class="w-full" @click="closeMobileMenu">
            <UButton icon="i-lucide-calendar" block class="rounded-xl justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
              Book Appointment
            </UButton>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 md:py-28 overflow-hidden bg-gradient-to-b from-neutral-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div v-if="b?.review_rating" class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-50 border border-amber-200/60 text-amber-900 text-xs sm:text-sm font-medium">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span>{{ b.review_rating }} Rating</span>
                <span class="text-amber-700/60">•</span>
                <span class="text-amber-800/80">{{ b.review_count || 0 }} Verified Patient Reviews</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-neutral-900 tracking-tight text-balance leading-[1.1]">
                {{ b?.title || 'Advanced Dental Care & Implant Center' }}
              </h1>

              <p class="text-lg sm:text-xl text-neutral-600 max-w-2xl mx-auto lg:mx-0 text-pretty font-normal">
                Dedicated dental clinic offering comprehensive care, cosmetic dentistry, advanced implants, and orthodontics in {{ b?.complete_address?.city || 'Karachi' }}. Focused on patient comfort and lasting smiles.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-3 pt-2">
                <a href="#contact" class="w-full sm:w-auto">
                  <UButton icon="i-lucide-calendar" size="xl" block class="rounded-2xl bg-(--brand) hover:bg-(--brand-dark) text-white px-8 font-semibold shadow-sm">
                    Book an Appointment
                  </UButton>
                </a>
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="w-full sm:w-auto">
                  <UButton icon="i-lucide-phone" color="neutral" variant="outline" size="xl" block class="rounded-2xl px-6 font-semibold">
                    Call {{ b.phone }}
                  </UButton>
                </a>
              </div>

              <div class="pt-6 grid grid-cols-3 gap-4 border-t border-neutral-200/80 max-w-lg mx-auto lg:mx-0">
                <div>
                  <div class="text-2xl font-bold text-neutral-900">4.8/5</div>
                  <div class="text-xs text-neutral-500 font-medium">Patient Score</div>
                </div>
                <div>
                  <div class="text-2xl font-bold text-neutral-900">60+</div>
                  <div class="text-xs text-neutral-500 font-medium">Reviews</div>
                </div>
                <div>
                  <div class="text-2xl font-bold text-neutral-900">7 Days</div>
                  <div class="text-xs text-neutral-500 font-medium">Open Weekly</div>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 rounded-3xl bg-gradient-to-tr from-teal-500/20 to-teal-100/40 blur-xl opacity-70"></div>
                <div class="relative rounded-3xl overflow-hidden border border-neutral-200 shadow-xl bg-neutral-100 aspect-[4/5]">
                  <img 
                    v-if="b?.thumbnail" 
                    :src="b.thumbnail" 
                    :alt="b?.title || 'Clinic thumbnail'" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-teal-50 text-teal-800 text-center">
                    <UIcon name="i-lucide-stethoscope" class="size-16 mb-4 text-teal-600" />
                    <span class="font-bold text-lg">{{ b?.title || 'Dental Clinic' }}</span>
                    <span class="text-sm text-teal-600 mt-1">Professional Care & Implants</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-neutral-200 bg-neutral-50/70 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="flex flex-col items-center justify-center p-3">
              <div class="size-10 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center mb-2">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <span class="text-xs text-neutral-500 font-medium uppercase tracking-wider">Location</span>
              <span class="text-sm font-semibold text-neutral-900 mt-0.5">{{ b?.complete_address?.city || 'Shah Faisal Town' }}</span>
            </div>
            <div class="flex flex-col items-center justify-center p-3">
              <div class="size-10 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center mb-2">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <span class="text-xs text-neutral-500 font-medium uppercase tracking-wider">Hours</span>
              <span class="text-sm font-semibold text-neutral-900 mt-0.5">Daily 4 PM – 11 PM</span>
            </div>
            <div class="flex flex-col items-center justify-center p-3">
              <div class="size-10 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center mb-2">
                <UIcon name="i-lucide-shield-check" class="size-5" />
              </div>
              <span class="text-xs text-neutral-500 font-medium uppercase tracking-wider">Rating</span>
              <span class="text-sm font-semibold text-neutral-900 mt-0.5">{{ b?.review_rating || '4.8' }} / 5.0 ({{ b?.review_count || 0 }} reviews)</span>
            </div>
            <div class="flex flex-col items-center justify-center p-3">
              <div class="size-10 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center mb-2">
                <UIcon name="i-lucide-award" class="size-5" />
              </div>
              <span class="text-xs text-neutral-500 font-medium uppercase tracking-wider">Specialty</span>
              <span class="text-sm font-semibold text-neutral-900 mt-0.5">Implants & Orthodontics</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
                About Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
                Committed to Gentle, Professional Dental Care
              </h2>
              <p class="text-neutral-600 text-base sm:text-lg leading-relaxed">
                Located in {{ b?.complete_address?.city || 'Shah Faisal Town' }}, {{ b?.title || 'DR NOMAN ALI DENTAL CLINIC AND IMPLANT CENTER' }} provides comprehensive oral health solutions. Patients frequently highlight our cooperative staff, pain-free procedures, and exceptional attention to detail.
              </p>
              <p class="text-neutral-600 text-base leading-relaxed">
                Whether you require routine scaling and polishing, teeth whitening, orthodontic care, or specialized dental implants, our practice ensures a comfortable, patient-first environment.
              </p>
              <div class="pt-4 flex items-center gap-4">
                <a href="#contact">
                  <UButton class="rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
                    Schedule a Visit
                  </UButton>
                </a>
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="text-sm font-semibold text-neutral-900 hover:text-teal-700 flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="size-4" />
                  <span>{{ b.phone }}</span>
                </a>
              </div>
            </div>
            <div class="lg:col-span-6 grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div class="bg-neutral-50 p-6 rounded-3xl border border-neutral-200 space-y-3">
                <div class="size-12 rounded-2xl bg-teal-100 text-teal-800 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-smile" class="size-6" />
                </div>
                <h3 class="font-bold text-lg text-neutral-900">Patient Comfort</h3>
                <p class="text-sm text-neutral-600">
                  Gentle procedures designed to minimize anxiety and discomfort during your visit.
                </p>
              </div>
              <div class="bg-neutral-50 p-6 rounded-3xl border border-neutral-200 space-y-3 sm:translate-y-6">
                <div class="size-12 rounded-2xl bg-teal-100 text-teal-800 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-cpu" class="size-6" />
                </div>
                <h3 class="font-bold text-lg text-neutral-900">Advanced Implants</h3>
                <p class="text-sm text-neutral-600">
                  State-of-the-art dental implant procedures delivering durable, natural-looking results.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Categories Section -->
      <section id="services" class="py-20 md:py-28 bg-neutral-50/50 border-y border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Our Specialties
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
              Comprehensive Dental Services
            </h2>
            <p class="text-neutral-600 text-base">
              Explore our core dental specialties designed to protect, restore, and enhance your smile.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div 
              v-for="(cat, index) in safeArr<string>(b?.categories)" 
              :key="index"
              class="bg-white p-8 rounded-3xl border border-neutral-200/80 shadow-xs hover:shadow-md transition-all space-y-4 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-2xl bg-teal-50 text-teal-700 flex items-center justify-center border border-teal-100">
                  <UIcon :name="index === 0 ? 'i-lucide-stethoscope' : index === 1 ? 'i-lucide-sparkles' : index === 2 ? 'i-lucide-shield-plus' : 'i-lucide-activity'" class="size-6" />
                </div>
                <h3 class="font-bold text-xl text-neutral-900">{{ cat }}</h3>
                <p class="text-sm text-neutral-600 leading-relaxed">
                  Professional {{ cat.toLowerCase() }} delivered with personalized attention and high-grade standards.
                </p>
              </div>
              <div class="pt-4 border-t border-neutral-100">
                <a href="#contact" class="text-xs font-semibold text-teal-700 hover:text-teal-900 flex items-center gap-1">
                  <span>Enquire about this service</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
                Patient Trust
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
                Why Patients Recommend Dr. Noman Ali
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                Based on verified reviews from our community, patients consistently appreciate our cooperative environment, clinical precision, and patient-first ethos.
              </p>
              <div class="pt-2">
                <a href="#contact">
                  <UButton class="rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
                    Book Your Visit
                  </UButton>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-neutral-50 p-6 rounded-3xl border border-neutral-200/80 space-y-3">
                <div class="text-teal-700 font-bold text-xl">01</div>
                <h3 class="font-bold text-lg text-neutral-900">Cooperative & Caring Staff</h3>
                <p class="text-sm text-neutral-600">
                  Patients frequently mention the welcoming atmosphere and supportive care provided throughout every appointment.
                </p>
              </div>
              <div class="bg-neutral-50 p-6 rounded-3xl border border-neutral-200/80 space-y-3">
                <div class="text-teal-700 font-bold text-xl">02</div>
                <h3 class="font-bold text-lg text-neutral-900">Pain-Free Experience</h3>
                <p class="text-sm text-neutral-600">
                  Advanced techniques for scaling, polishing, teeth whitening, and implants ensuring utmost comfort.
                </p>
              </div>
              <div class="bg-neutral-50 p-6 rounded-3xl border border-neutral-200/80 space-y-3">
                <div class="text-teal-700 font-bold text-xl">03</div>
                <h3 class="font-bold text-lg text-neutral-900">Exceptional Results</h3>
                <p class="text-sm text-neutral-600">
                  Exceeding patient expectations with precision cosmetic dentistry and durable implant restorations.
                </p>
              </div>
              <div class="bg-neutral-50 p-6 rounded-3xl border border-neutral-200/80 space-y-3">
                <div class="text-teal-700 font-bold text-xl">04</div>
                <h3 class="font-bold text-lg text-neutral-900">Convenient Daily Hours</h3>
                <p class="text-sm text-neutral-600">
                  Open 7 days a week from 4 PM to 11 PM to accommodate your busy schedule.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-neutral-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">
            Ready for a Healthier, Brighter Smile?
          </h2>
          <p class="text-neutral-400 max-w-xl mx-auto text-base">
            Contact us today to book an appointment for dental implants, whitening, or routine consultation.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a href="#contact">
              <UButton size="lg" class="rounded-2xl bg-teal-600 hover:bg-teal-500 text-white font-semibold px-8">
                Book Appointment Now
              </UButton>
            </a>
            <a v-if="b?.phone" :href="`tel:${b.phone}`">
              <UButton size="lg" color="neutral" variant="outline" class="rounded-2xl border-neutral-700 text-white hover:bg-neutral-800 font-semibold px-6">
                Call {{ b.phone }}
              </UButton>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Patient Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
              Selected Reviews
            </h2>
            <div class="flex items-center justify-center gap-2 text-amber-500 pt-1">
              <UIcon name="i-lucide-star" class="size-5 fill-current" />
              <span class="font-bold text-xl text-neutral-900">{{ b?.review_rating || '4.8' }}</span>
              <span class="text-neutral-500 text-sm">({{ b?.review_count || 0 }} total reviews)</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-2 gap-6 max-w-4xl mx-auto">
            <div 
              v-for="(rev, idx) in safeArr<any>(b?.user_reviews).filter(r => cleanText(r?.Description))" 
              :key="idx"
              class="bg-neutral-50 p-8 rounded-3xl border border-neutral-200/80 flex flex-col justify-between space-y-4"
            >
              <div class="space-y-4">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="s in (rev.Rating || 5)" :key="s" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <p class="text-neutral-700 text-base leading-relaxed italic">
                  "{{ rev.Description }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-neutral-200/60">
                <img 
                  v-if="rev.ProfilePicture" 
                  :src="rev.ProfilePicture" 
                  :alt="rev.Name || 'Patient'" 
                  class="size-10 rounded-full object-cover border border-neutral-300"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="size-10 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center text-sm">
                  {{ (rev.Name || 'P').charAt(0) }}
                </div>
                <div>
                  <div class="font-bold text-sm text-neutral-900">{{ rev.Name || 'Verified Patient' }}</div>
                  <div class="text-xs text-neutral-500">{{ rev.published_at ? new Date(rev.published_at).toLocaleDateString() : 'Recent review' }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 md:py-28 bg-neutral-50/50 border-y border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Schedule
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-neutral-600 text-base">
              We are open 7 days a week to provide reliable dental care when you need it.
            </p>
          </div>

          <div class="bg-white rounded-3xl border border-neutral-200/80 shadow-xs overflow-hidden">
            <div class="divide-y divide-neutral-100">
              <div 
                v-for="(times, day) in (b?.open_hours || {})" 
                :key="day"
                class="flex items-center justify-between px-6 py-4 sm:px-8 text-sm"
                :class="{'bg-teal-50/50 font-semibold text-teal-900': todayName === day, 'text-neutral-700': todayName !== day}"
              >
                <div class="flex items-center gap-3">
                  <span class="w-28 font-medium">{{ day }}</span>
                  <span v-if="todayName === day" class="text-xs px-2 py-0.5 rounded-full bg-teal-100 text-teal-800 font-medium">Today</span>
                </div>
                <div class="font-medium">
                  <span v-for="(t, ti) in safeArr<string>(times)" :key="ti">
                    {{ t }}
                  </span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
                Visit Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
                Our Location & Directions
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                {{ b?.address || 'MC 177 Street 5, Karachi, Asifabad Green Town Shah Faisal Colony, Shah Faisal Town, 75230, Pakistan' }}
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="b?.phone" class="flex items-center gap-3 text-neutral-700">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center border border-teal-100 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-500 font-medium">Phone Number</div>
                    <a :href="`tel:${b.phone}`" class="font-semibold text-neutral-900 hover:text-teal-700">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-neutral-700">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center border border-teal-100 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-500 font-medium">Area</div>
                    <div class="font-semibold text-neutral-900">{{ b?.complete_address?.city || 'Shah Faisal Town, Karachi' }}</div>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="b?.link || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || '')}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                >
                  <UButton icon="i-lucide-map" class="rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
                    Open in Google Maps
                  </UButton>
                </a>
              </div>
            </div>

            <!-- Map Embed -->
            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden border border-neutral-200 shadow-sm aspect-[16/10] bg-neutral-100 relative">
                <iframe 
                  v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude || b.longtitude}&z=15&output=embed`"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic location map"
                ></iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 text-neutral-500">
                  <UIcon name="i-lucide-map-pin" class="size-12 mb-2 text-teal-600" />
                  <span>Map directions available via Google Maps</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 md:py-28 bg-neutral-50/50 border-y border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              FAQ
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600 text-base">
              Find quick answers regarding our appointments, operating hours, and location.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-neutral-200 p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-lg">
                <span>What are your operating hours?</span>
                <span class="transition-transform duration-200 group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-base leading-relaxed">
                We are open 7 days a week from 4:00 PM to 11:00 PM across Monday through Sunday.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-neutral-200 p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-lg">
                <span>Where is the clinic located?</span>
                <span class="transition-transform duration-200 group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-base leading-relaxed">
                Our clinic is located at {{ b?.address || 'MC 177 Street 5, Karachi, Asifabad Green Town Shah Faisal Colony, Shah Faisal Town, 75230, Pakistan' }}.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-neutral-200 p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-lg">
                <span>How can I book an appointment?</span>
                <span class="transition-transform duration-200 group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-base leading-relaxed">
                You can easily book an appointment by calling us directly at {{ b?.phone || '+92 313 0220931' }} or by submitting the contact form on this page.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-neutral-200 p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-lg">
                <span>What dental services do you offer?</span>
                <span class="transition-transform duration-200 group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-base leading-relaxed">
                We specialize in general dental care, cosmetic dentistry, dental implants, scaling and polishing, teeth whitening, and orthodontic treatments.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
                Get in Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
                Contact Our Practice
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                Have questions or want to schedule your next dental visit? Reach out via phone or use our contact form.
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="b?.phone" class="flex items-center gap-3 text-neutral-700">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center border border-teal-100 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-500 font-medium">Call Us</div>
                    <a :href="`tel:${b.phone}`" class="font-semibold text-neutral-900 hover:text-teal-700">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-neutral-700">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center border border-teal-100 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-500 font-medium">Location</div>
                    <div class="font-semibold text-neutral-900 text-sm">{{ b?.address || 'Karachi, Pakistan' }}</div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7 bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-200/80 shadow-xs">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <div>
                  <h3 class="text-xl font-bold text-neutral-900">Send Us a Message</h3>
                  <p class="text-sm text-neutral-600 mt-1">Fill out the form below to prepare your enquiry.</p>
                </div>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-input">Website</label>
                  <input type="text" id="website-input" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div class="space-y-2">
                    <label for="contact-name" class="block text-sm font-semibold text-neutral-900">
                      Your Name <span class="text-red-500">*</span>
                    </label>
                    <input 
                      id="contact-name" 
                      type="text" 
                      v-model="contactForm.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="John Doe" 
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-email" class="block text-sm font-semibold text-neutral-900">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input 
                      id="contact-email" 
                      type="email" 
                      v-model="contactForm.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="john@example.com" 
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="contact-phone" class="block text-sm font-semibold text-neutral-900">
                    Phone Number (Optional)
                  </label>
                  <input 
                    id="contact-phone" 
                    type="tel" 
                    v-model="contactForm.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 ..." 
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                  />
                </div>

                <div class="space-y-2">
                  <label for="contact-message" class="block text-sm font-semibold text-neutral-900">
                    Message <span class="text-red-500">*</span>
                  </label>
                  <textarea 
                    id="contact-message" 
                    v-model="contactForm.message" 
                    required 
                    maxlength="2000"
                    rows="4"
                    placeholder="Please describe your appointment request or inquiry..." 
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                  ></textarea>
                </div>

                <div>
                  <UButton 
                    type="submit" 
                    size="lg" 
                    class="w-full rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold justify-center py-3.5"
                    :disabled="formStatus === 'sending'"
                  >
                    Send Message via Email App
                  </UButton>
                </div>

                <!-- Feedback States -->
                <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 rounded-xl bg-teal-50 border border-teal-200 text-teal-800 text-sm space-y-1">
                  <div class="font-bold flex items-center gap-2">
                    <UIcon name="i-lucide-check-circle" class="size-4" />
                    <span>Email application opened</span>
                  </div>
                  <p>Your email app should have opened with your message ready. If it did not, please contact us directly at <span class="font-semibold">{{ b?.phone || '+92 313 0220931' }}</span>.</p>
                </div>

                <div v-if="formStatus === 'error'" aria-live="polite" class="p-4 rounded-xl bg-red-50 border border-red-200 text-red-800 text-sm space-y-1">
                  <div class="font-bold flex items-center gap-2">
                    <UIcon name="i-lucide-alert-circle" class="size-4" />
                    <span>Submission error</span>
                  </div>
                  <p>{{ formErrorMessage }}</p>
                </div>

                <p class="text-xs text-neutral-500 text-center">
                  This form opens your email app with your message ready to send. We do not store submissions on external servers.
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-8 rounded-lg bg-teal-600 text-white flex items-center justify-center font-bold text-sm">
                <UIcon name="i-lucide-stethoscope" class="size-4" />
              </div>
              <span class="font-bold text-white text-base tracking-tight">
                {{ b?.title || 'Dental Clinic' }}
              </span>
            </div>
            <p class="text-sm text-neutral-400 max-w-sm leading-relaxed">
              Professional dental care, cosmetic dentistry, and advanced dental implants in {{ b?.complete_address?.city || 'Karachi' }}.
            </p>
          </div>

          <div class="space-y-3">
            <div class="text-sm font-semibold text-white uppercase tracking-wider">Quick Links</div>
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
            <div class="text-sm font-semibold text-white uppercase tracking-wider">Contact Info</div>
            <ul class="space-y-2 text-sm">
              <li v-if="b?.phone">
                <a :href="`tel:${b.phone}`" class="hover:text-white transition-colors">{{ b.phone }}</a>
              </li>
              <li class="text-neutral-400">
                {{ b?.address || 'Karachi, Pakistan' }}
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500">
          <div>
            &copy; {{ new Date().getFullYear() }} {{ b?.title || 'Dental Clinic' }}. All rights reserved.
          </div>
          <div class="mt-4 sm:mt-0">
            Professional Healthcare Services
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex-1">
        <UButton icon="i-lucide-phone" color="neutral" variant="outline" size="lg" block class="rounded-xl justify-center font-semibold">
          Call Now
        </UButton>
      </a>
      <a href="#contact" class="flex-1">
        <UButton icon="i-lucide-calendar" size="lg" block class="rounded-xl justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold">
          Book Visit
        </UButton>
      </a>
    </div>
  </div>
</template>
