<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {
  longitude: 67.03336399999999,
  title: "VS DENTAL",
  categories: ["Dental clinic"],
  category: "Dental clinic",
  address: "R2RM+28Q VS DENTAL, Vs dental at bridge view apartment macniel road frere town, Clifton, Karachi, Pakistan",
  open_hours: {},
  web_site: "",
  phone: "+92 333 1350070",
  review_count: 1,
  review_rating: 5,
  latitude: 24.8400903,
  longtitude: 67.03336399999999,
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "Clifton",
    street: "R2RM+28Q, Vs dental at bridge view apartment macniel road frere town",
    city: "Karachi",
    postal_code: "",
    state: "",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Shakeel Masih",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKc-Ie0Fv3-9Rrn2bjNrkYdP_YDg8pOdnqogy512U0ex3p3ug=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Bridgeview Clinic is a very satisfying place. I took my son here, and it's great for adults and kids alike. The environment is neat and clean, the staff is very cooperative, and the doctors treat patients with great hygiene. Whether it's kids or adults, they provide every kind of treatment in a very hygienic way. I'm very satisfied and would personally recommend this place 😊",
      When: "10 months ago",
      review_id: "sample-1",
      published_at: "2026-01-17T09:59:46.147684Z"
    }
  ],
  images: [],
  emails: null
})

const businessTitle = computed(() => b.value?.title?.trim() || 'VS DENTAL')
const businessCategory = computed(() => b.value?.category?.trim() || 'Dental clinic')
const businessCity = computed(() => b.value?.complete_address?.city?.trim() || 'Karachi')
const businessBorough = computed(() => b.value?.complete_address?.borough?.trim() || '')
const businessPhone = computed(() => b.value?.phone?.trim() || '')
const businessAddress = computed(() => b.value?.address?.trim() || '')

useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${businessBorough.value ? businessBorough.value + ', ' : ''}${businessCity.value}`,
  description: `Professional ${businessCategory.value.toLowerCase()} located in ${businessCity.value}. Patient-focused dental care for adults and children with high hygiene standards.`,
  ogTitle: `${businessTitle.value} | ${businessCategory.value}`,
  ogDescription: `Professional ${businessCategory.value.toLowerCase()} located in ${businessCity.value}. Patient-focused dental care for adults and children with high hygiene standards.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | ${businessCategory.value}`,
  twitterDescription: `Professional ${businessCategory.value.toLowerCase()} located in ${businessCity.value}. Patient-focused dental care for adults and children with high hygiene standards.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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
    name: `${businessTitle.value} Home`
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    name: businessTitle.value,
    image: b.value?.thumbnail || undefined,
    telephone: businessPhone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || businessAddress.value,
      addressLocality: businessCity.value,
      addressRegion: b.value?.complete_address?.state || undefined,
      postalCode: b.value?.complete_address?.postal_code || undefined,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: b.value?.latitude && (b.value?.longitude || b.value?.longtitude) ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude || b.value.longtitude
    } : undefined
  })
])

const mobileMenuOpen = ref(false)

function closeMobileMenu() {
  mobileMenuOpen.value = false
}

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

function handleContactSubmit() {
  formErrorMessage.value = ''
  
  if (contactForm.value.website.trim() !== '') {
    formStatus.value = 'success'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()
  const phone = contactForm.value.phone.trim()

  if (!name || name.length > 100) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a valid name (maximum 100 characters).'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a valid email address.'
    return
  }

  if (phone && phone.length > 30) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Phone number is too long (maximum 30 characters).'
    return
  }

  if (!message || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please enter a message (maximum 2000 characters).'
    return
  }

  formStatus.value = 'sending'

  const recipient = (b.value?.emails && b.value.emails.length > 0) ? b.value.emails[0] : 'info@vsdental.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch (err) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Unable to open your email client automatically. Please contact us directly.'
  }
}

const faqs = [
  {
    question: "What treatments are available at VS Dental?",
    answer: "VS Dental provides comprehensive dental care for both adults and children, maintaining high hygiene standards across all clinical procedures."
  },
  {
    question: "Are children treated at the clinic?",
    answer: "Yes, our practice is fully equipped and welcoming for patients of all ages, including young children and families."
  },
  {
    question: "How can I book an appointment or consult with a doctor?",
    answer: "You can reach us directly by phone or send an enquiry using the contact form on this page to discuss your dental care requirements."
  },
  {
    question: "Where is the clinic located?",
    answer: "We are located at Bridge View Apartment, Macniel Road, Frere Town, Clifton, Karachi."
  }
]

const reviewsList = computed(() => {
  const list = []
  if (Array.isArray(b.value?.user_reviews)) {
    list.push(...b.value.user_reviews)
  }
  if (Array.isArray(b.value?.user_reviews_extended)) {
    list.push(...b.value.user_reviews_extended)
  }
  const unique = new Map()
  for (const rev of list) {
    const id = rev.review_id || rev.Name + rev.When
    if (!unique.has(id) && (rev.Description || rev.text_original || rev.text_translated)) {
      unique.set(id, rev)
    }
  }
  return Array.from(unique.values()).slice(0, 6)
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng && Number.isFinite(lat) && Number.isFinite(lng)) {
    return `https://www.google.com/maps/embed/v1/place?key=&q=${lat},${lng}`
  }
  const addr = b.value?.address || 'Clifton Karachi Pakistan'
  return `https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(addr)}`
})
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-800 antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900">
      Skip to main content
    </a>

    <!-- Header / Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        
        <a href="#" class="flex items-center gap-2 group">
          <span class="font-bold tracking-tight text-xl sm:text-2xl text-stone-900 group-hover:text-(--brand) transition-colors">
            {{ businessTitle }}
          </span>
          <UBadge variant="subtle" color="primary" class="hidden sm:inline-flex text-xs font-medium">
            {{ businessCategory }}
          </UBadge>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-stone-900 transition-colors">About</a>
          <a href="#services" class="hover:text-stone-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-stone-900 transition-colors">Reviews</a>
          <a href="#location" class="hover:text-stone-900 transition-colors">Location</a>
          <a href="#faq" class="hover:text-stone-900 transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-stone-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-stone-900 bg-stone-100 hover:bg-stone-200 px-4 py-2.5 rounded-xl transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center font-semibold text-sm text-white bg-(--brand) hover:bg-(--brand-dark) px-5 py-2.5 rounded-xl transition-colors shadow-xs">
            Book Visit
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          type="button" 
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>

      </div>

      <!-- Mobile Nav Drawer -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-navigation"
        class="md:hidden border-b border-stone-200 bg-white px-4 py-6 space-y-4 shadow-lg"
      >
        <nav class="flex flex-col space-y-3 text-base font-medium text-stone-700">
          <a href="#about" class="px-3 py-2 rounded-lg hover:bg-stone-50" @click="closeMobileMenu">About</a>
          <a href="#services" class="px-3 py-2 rounded-lg hover:bg-stone-50" @click="closeMobileMenu">Services</a>
          <a href="#reviews" class="px-3 py-2 rounded-lg hover:bg-stone-50" @click="closeMobileMenu">Reviews</a>
          <a href="#location" class="px-3 py-2 rounded-lg hover:bg-stone-50" @click="closeMobileMenu">Location</a>
          <a href="#faq" class="px-3 py-2 rounded-lg hover:bg-stone-50" @click="closeMobileMenu">FAQ</a>
          <a href="#contact" class="px-3 py-2 rounded-lg hover:bg-stone-50" @click="closeMobileMenu">Contact</a>
        </nav>
        <div class="pt-4 border-t border-stone-100 flex flex-col gap-3">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="flex items-center justify-center gap-2 font-semibold text-stone-900 bg-stone-100 p-3 rounded-xl">
            <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" class="flex items-center justify-center font-semibold text-white bg-(--brand) p-3 rounded-xl shadow-xs" @click="closeMobileMenu">
            Book Visit
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-(--brand-soft) via-white to-white py-16 sm:py-24 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 border border-teal-100 text-(--brand-ink) text-xs sm:text-sm font-medium">
                <UIcon name="i-lucide-shield-check" class="size-4 text-(--brand)" />
                <span>Professional & Hygienic Dental Care in {{ businessCity }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 text-balance">
                {{ businessTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-stone-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Dedicated dental clinic providing comprehensive treatments for adults and children in a neat, welcoming environment with uncompromising hygiene standards.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-8 py-3.5 rounded-xl transition-all shadow-sm">
                  Book Your Visit
                </a>
                <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="w-full sm:w-auto inline-flex items-center justify-center font-semibold text-stone-800 bg-white hover:bg-stone-50 border border-stone-200 px-6 py-3.5 rounded-xl transition-all">
                  <UIcon name="i-lucide-phone" class="size-4 mr-2 text-(--brand)" />
                  Call Clinic
                </a>
              </div>

              <div v-if="b?.review_count" class="pt-6 flex items-center justify-center lg:justify-start gap-3 text-sm text-stone-600 border-t border-stone-200/60 max-w-md mx-auto lg:mx-0">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span class="font-semibold text-stone-900">{{ b.review_rating }} / 5.0</span>
                <span class="text-stone-400">•</span>
                <span>Based on verified patient reviews</span>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/3 rounded-3xl bg-teal-900/5 border border-stone-200 p-8 flex flex-col justify-between shadow-xl shadow-stone-950/5 relative overflow-hidden">
                  <div class="absolute -right-12 -top-12 size-48 rounded-full bg-(--brand)/10 blur-2xl pointer-events-none"></div>
                  
                  <div class="space-y-3">
                    <div class="size-12 rounded-2xl bg-(--brand) text-white flex items-center justify-center shadow-md">
                      <UIcon name="i-lucide-stethoscope" class="size-6" />
                    </div>
                    <h3 class="text-xl font-bold text-stone-900">Family & Pediatric Care</h3>
                    <p class="text-sm text-stone-600">
                      Providing gentle, thorough dental treatments tailored for patients of all ages in Clifton, Karachi.
                    </p>
                  </div>

                  <div class="pt-6 border-t border-stone-200/80 grid grid-cols-2 gap-4 text-left">
                    <div>
                      <div class="text-2xl font-bold text-stone-900">100%</div>
                      <div class="text-xs text-stone-500">Hygiene Standard</div>
                    </div>
                    <div>
                      <div class="text-2xl font-bold text-stone-900">All Ages</div>
                      <div class="text-xs text-stone-500">Adults & Children</div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-stone-200 bg-stone-50/50 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="space-y-1">
              <div class="text-xs font-semibold uppercase tracking-wider text-stone-400">Category</div>
              <div class="text-base font-bold text-stone-900">{{ businessCategory }}</div>
            </div>

            <div class="space-y-1">
              <div class="text-xs font-semibold uppercase tracking-wider text-stone-400">Location</div>
              <div class="text-base font-bold text-stone-900">{{ businessBorough || businessCity }}</div>
            </div>

            <div class="space-y-1">
              <div class="text-xs font-semibold uppercase tracking-wider text-stone-400">Patient Rating</div>
              <div class="text-base font-bold text-stone-900 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-current" />
                <span>{{ b?.review_rating || '5.0' }} ({{ b?.review_count || 1 }} review)</span>
              </div>
            </div>

            <div class="space-y-1">
              <div class="text-xs font-semibold uppercase tracking-wider text-stone-400">Direct Contact</div>
              <div class="text-base font-bold text-stone-900 truncate">{{ businessPhone || 'Available by phone' }}</div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-(--brand)">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 text-balance">
                Committed to healthy smiles and gentle patient care
              </h2>
              <p class="text-stone-600 text-base sm:text-lg leading-relaxed text-pretty">
                Located conveniently at Bridge View Apartment on Macniel Road, Frere Town, Clifton, Karachi, {{ businessTitle }} is dedicated to delivering professional dental services in a clean, friendly, and reassuring environment.
              </p>
              <p class="text-stone-600 text-base leading-relaxed text-pretty">
                Whether you are bringing in your children for a routine checkup or seeking adult dental treatments, our cooperative staff and experienced doctors ensure every procedure is performed with strict hygiene standards and personal care.
              </p>

              <div class="grid sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3 p-4 rounded-2xl bg-stone-50 border border-stone-100">
                  <div class="size-8 rounded-xl bg-teal-100 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900 text-sm">Patient Comfort</h3>
                    <p class="text-xs text-stone-500 mt-0.5">Gentle approach suited for both kids and adults.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-4 rounded-2xl bg-stone-50 border border-stone-100">
                  <div class="size-8 rounded-xl bg-teal-100 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900 text-sm">Strict Hygiene</h3>
                    <p class="text-xs text-stone-500 mt-0.5">Uncompromising sterilization and cleanliness standards.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-stone-100 rounded-3xl p-8 sm:p-12 border border-stone-200 space-y-6">
                <h3 class="text-xl font-bold text-stone-900">Clinic Highlights</h3>
                <ul class="space-y-4 text-stone-700">
                  <li class="flex items-center gap-3">
                    <span class="size-2 rounded-full bg-(--brand)"></span>
                    <span>Professional dental consultation and diagnosis</span>
                  </li>
                  <li class="flex items-center gap-3">
                    <span class="size-2 rounded-full bg-(--brand)"></span>
                    <span>Comprehensive care for adults and pediatric patients</span>
                  </li>
                  <li class="flex items-center gap-3">
                    <span class="size-2 rounded-full bg-(--brand)"></span>
                    <span>Cooperative and attentive clinic staff</span>
                  </li>
                  <li class="flex items-center gap-3">
                    <span class="size-2 rounded-full bg-(--brand)"></span>
                    <span>Accessible location in Clifton, Karachi</span>
                  </li>
                </ul>
                <div class="pt-4 border-t border-stone-200">
                  <a href="#contact" class="inline-flex items-center justify-center w-full font-semibold text-stone-900 bg-white hover:bg-stone-50 border border-stone-300 py-3 rounded-xl transition-colors">
                    Schedule Your Consultation
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 sm:py-28 bg-stone-50/60 border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-(--brand)">
              Our Offerings
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Comprehensive Dental Treatments
            </h2>
            <p class="text-stone-600 text-base sm:text-lg">
              Professional dental care delivered with precision, hygiene, and patient comfort in mind.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-3xl border border-stone-200 shadow-xs space-y-4 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-smile" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-stone-900">General Dentistry</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Routine checkups, cleanings, and preventative oral health treatments designed to keep your smile healthy and vibrant.
                </p>
              </div>
              <div class="pt-4 border-t border-stone-100">
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">
                  <span>Enquire about treatment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-stone-200 shadow-xs space-y-4 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-users" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-stone-900">Family & Pediatric Care</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Patient and friendly dental treatments suitable for children and adults alike, ensuring a stress-free experience for the whole family.
                </p>
              </div>
              <div class="pt-4 border-t border-stone-100">
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">
                  <span>Enquire about treatment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-stone-200 shadow-xs space-y-4 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-shield-alert" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-stone-900">Hygienic Procedures</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Every procedure is executed with strict medical hygiene and top-tier sterilization practices for maximum safety and peace of mind.
                </p>
              </div>
              <div class="pt-4 border-t border-stone-100">
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">
                  <span>Enquire about treatment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 sm:py-20 bg-stone-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white text-balance">
            Ready to experience professional and gentle dental care?
          </h2>
          <p class="text-stone-300 max-w-xl mx-auto text-base sm:text-lg">
            Contact our clinic today to book an appointment for yourself or your family members.
          </p>
          <div class="pt-2 flex flex-col sm:flex-row items-center justify-center gap-4">
            <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center font-semibold text-stone-900 bg-white hover:bg-stone-100 px-8 py-3.5 rounded-xl transition-all shadow-sm">
              Get in Touch
            </a>
            <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="w-full sm:w-auto inline-flex items-center justify-center font-semibold text-white bg-stone-800 hover:bg-stone-700 border border-stone-700 px-6 py-3.5 rounded-xl transition-all">
              <UIcon name="i-lucide-phone" class="size-4 mr-2 text-teal-400" />
              <span>{{ businessPhone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 sm:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-(--brand)">
              Patient Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Selected reviews
            </h2>
            <p class="text-stone-600 text-base sm:text-lg">
              Read what patients have to say about their experience at {{ businessTitle }}.
            </p>
          </div>

          <div v-if="reviewsList.length > 0" class="grid md:grid-cols-1 max-w-2xl mx-auto gap-8">
            <div 
              v-for="(rev, idx) in reviewsList" 
              :key="rev.review_id || idx"
              class="bg-stone-50 border border-stone-200/80 p-8 rounded-3xl space-y-6 shadow-xs"
            >
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-4">
                  <UAvatar 
                    v-if="rev.ProfilePicture" 
                    :src="rev.ProfilePicture" 
                    :alt="rev.Name || 'Reviewer'" 
                    size="lg" 
                  />
                  <div v-else class="size-12 rounded-full bg-teal-100 text-(--brand) font-bold flex items-center justify-center">
                    {{ (rev.Name || 'P').charAt(0) }}
                  </div>
                  <div>
                    <h3 class="font-bold text-stone-900 text-base">{{ rev.Name || 'Verified Patient' }}</h3>
                    <p class="text-xs text-stone-500">{{ rev.When || 'Recent review' }}</p>
                  </div>
                </div>
                <div class="flex items-center text-amber-500 bg-white px-3 py-1.5 rounded-full border border-stone-200">
                  <UIcon name="i-lucide-star" class="size-4 fill-current mr-1" />
                  <span class="text-sm font-bold text-stone-900">{{ rev.Rating || 5 }}</span>
                </div>
              </div>

              <blockquote class="text-stone-700 text-base leading-relaxed italic">
                "{{ rev.text_original || rev.Description || rev.text_translated }}"
              </blockquote>

              <div class="text-xs text-stone-400 pt-2 border-t border-stone-200/60 flex items-center justify-between">
                <span>Source: Google Reviews</span>
                <a v-if="rev.author_url" :href="rev.author_url" target="_blank" rel="noopener noreferrer" class="hover:underline text-(--brand)">
                  View original review
                </a>
              </div>
            </div>
          </div>

          <div v-else class="text-center text-stone-500 py-12">
            No reviews available at the moment.
          </div>

        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 sm:py-28 bg-stone-50/60 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-(--brand)">
                Find Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Clinic Location & Directions
              </h2>
              <p class="text-stone-600 text-base leading-relaxed">
                We are conveniently located in Clifton, Karachi, ready to welcome patients seeking high-quality dental care.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-white border border-stone-200 text-(--brand) flex items-center justify-center shrink-0 shadow-xs">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900 text-sm">Address</h3>
                    <p class="text-stone-600 text-sm mt-0.5 leading-relaxed">{{ businessAddress }}</p>
                  </div>
                </div>

                <div v-if="businessPhone" class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-white border border-stone-200 text-(--brand) flex items-center justify-center shrink-0 shadow-xs">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900 text-sm">Phone</h3>
                    <a :href="`tel:${businessPhone}`" class="text-stone-600 text-sm mt-0.5 hover:text-(--brand) transition-colors block">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="b?.link || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessAddress)}`" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="inline-flex items-center justify-center font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-6 py-3 rounded-xl transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4 mr-2" />
                  Open in Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="w-full h-96 sm:h-[450px] rounded-3xl overflow-hidden border border-stone-200 shadow-md bg-stone-200">
                <iframe 
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="VS Dental location map"
                ></iframe>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 sm:py-28">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-(--brand)">
              Common Questions
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Frequently Asked Questions
            </h2>
            <p class="text-stone-600 text-base sm:text-lg">
              Find answers to common questions about our dental clinic, treatments, and patient care.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, idx) in faqs" 
              :key="idx"
              class="group bg-stone-50 border border-stone-200/80 rounded-2xl p-6 open:bg-white open:shadow-sm transition-all"
            >
              <summary class="flex items-center justify-between font-semibold text-stone-900 text-base sm:text-lg cursor-pointer list-none select-none">
                <span>{{ faq.question }}</span>
                <span class="size-8 rounded-full bg-stone-200/60 group-open:bg-teal-100 group-open:text-(--brand) flex items-center justify-center transition-colors shrink-0 ml-4">
                  <UIcon name="i-lucide-chevron-down" class="size-4 transition-transform group-open:rotate-180" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-base leading-relaxed text-pretty pt-2 border-t border-stone-200/60">
                {{ faq.answer }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 sm:py-28 bg-stone-50/60 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-(--brand)">
              Get in Touch
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Contact Us
            </h2>
            <p class="text-stone-600 text-base sm:text-lg">
              Reach out to schedule an appointment or ask any questions about our dental services.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-12 max-w-5xl mx-auto items-start">
            
            <div class="lg:col-span-5 space-y-8 bg-white p-8 sm:p-10 rounded-3xl border border-stone-200 shadow-xs">
              <h3 class="text-xl font-bold text-stone-900">Clinic Information</h3>
              
              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-stone-900 text-sm">Location</h4>
                    <p class="text-stone-600 text-sm mt-0.5 leading-relaxed">{{ businessAddress }}</p>
                  </div>
                </div>

                <div v-if="businessPhone" class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-stone-900 text-sm">Phone</h4>
                    <a :href="`tel:${businessPhone}`" class="text-stone-600 text-sm mt-0.5 hover:text-(--brand) transition-colors block font-medium">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-stone-900 text-sm">Availability</h4>
                    <p class="text-stone-600 text-sm mt-0.5">Contact us via phone or message to book your visit.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-3xl border border-stone-200 shadow-xs">
              <h3 class="text-xl font-bold text-stone-900 mb-6">Send an Enquiry</h3>
              
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-input">Website</label>
                  <input type="text" id="website-input" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-2">
                  <label for="contact-name" class="block text-sm font-semibold text-stone-900">Your Name <span class="text-red-500">*</span></label>
                  <input 
                    id="contact-name"
                    type="text" 
                    v-model="contactForm.name" 
                    required 
                    maxlength="100"
                    autocomplete="name"
                    placeholder="Enter your full name" 
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-stone-900 placeholder:text-stone-400 text-sm"
                  />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="contact-email" class="block text-sm font-semibold text-stone-900">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      id="contact-email"
                      type="email" 
                      v-model="contactForm.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="your.email@example.com" 
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-stone-900 placeholder:text-stone-400 text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-phone" class="block text-sm font-semibold text-stone-900">Phone Number (Optional)</label>
                    <input 
                      id="contact-phone"
                      type="tel" 
                      v-model="contactForm.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 XXX XXXXXXX" 
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-stone-900 placeholder:text-stone-400 text-sm"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="contact-message" class="block text-sm font-semibold text-stone-900">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="contact-message"
                    v-model="contactForm.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="Please let us know your appointment requirements or questions..." 
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-stone-900 placeholder:text-stone-400 text-sm resize-y"
                  ></textarea>
                </div>

                <div v-if="formStatus === 'error'" aria-live="polite" class="p-4 rounded-xl bg-red-50 border border-red-200 text-red-700 text-sm">
                  {{ formErrorMessage }}
                </div>

                <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 rounded-xl bg-teal-50 border border-teal-200 text-teal-900 text-sm space-y-1">
                  <p class="font-semibold">Your email application should have opened with your message.</p>
                  <p class="text-xs text-teal-700">If it did not open, please contact us directly at <span class="font-medium">info@vsdental.example</span> or call <span class="font-medium">{{ businessPhone }}</span>.</p>
                </div>

                <div>
                  <button 
                    type="submit" 
                    class="w-full inline-flex items-center justify-center font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) py-3.5 px-6 rounded-xl transition-colors shadow-xs min-h-[44px]"
                  >
                    Open Email App to Send Enquiry
                  </button>
                  <p class="text-xs text-stone-500 text-center mt-3">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

              </form>
            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 pb-12 border-b border-stone-800">
          
          <div class="space-y-4 md:col-span-2">
            <h3 class="text-xl font-bold text-white tracking-tight">{{ businessTitle }}</h3>
            <p class="text-sm text-stone-400 max-w-sm leading-relaxed">
              Professional dental clinic in {{ businessCity }}, delivering comprehensive and hygienic treatments for adults and children.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Contact</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="businessPhone">
                <a :href="`tel:${businessPhone}`" class="hover:text-white transition-colors">{{ businessPhone }}</a>
              </li>
              <li class="text-stone-400 text-xs leading-relaxed">
                {{ businessAddress }}
              </li>
            </ul>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-4">
            <span>{{ businessCategory }}</span>
            <span>•</span>
            <span>{{ businessCity }}</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a 
        v-if="businessPhone" 
        :href="`tel:${businessPhone}`" 
        class="flex-1 inline-flex items-center justify-center gap-2 font-semibold text-stone-900 bg-stone-100 hover:bg-stone-200 py-3 rounded-xl text-sm transition-colors min-h-[44px]"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 inline-flex items-center justify-center gap-2 font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) py-3 rounded-xl text-sm transition-colors shadow-xs min-h-[44px]"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>

  </div>
</template>
