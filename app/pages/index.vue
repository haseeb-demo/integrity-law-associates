<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

/**
 * DATA FETCHING & NORMALIZATION
 */
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Embedded fallback for SSR/Development robustness
const embedded = {
  "longitude": 74.3128744,
  "title": "Integrity Law Associates",
  "category": "Civil law attorney",
  "categories": ["Civil law attorney", "Business banking service", "Divorce lawyer", "Family law attorney", "Legal services", "Public defender's office", "Real estate attorney"],
  "address": "Lawyers' Lane, 5 Mozang Rd, Mozang Chungi, Lahore, 05411, Pakistan",
  "phone": "+92 322 4125131",
  "review_count": 53,
  "review_rating": 5,
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLeOVQfuL2Xu-QPEkIIEpLzI-cD2xYCC9eu9hexwkaHxAJDq-MEBvvH7T_sRGvhyOfhkfyNPPsgBooeaWDl9OHglAdUOvZuUVM9CNHRyT99xtmwoIKg4T5TsRe9eg-2CPVc8TVUt=w408-h544-k-no",
  "latitude": 31.5597605,
  "longtitude": 74.3128744,
  "complete_address": {
    "borough": "Mozang Chungi",
    "street": "Lawyers' Lane, 5 Mozang Rd",
    "city": "Lahore",
    "postal_code": "05411",
    "country": "PK"
  },
  "open_hours": {
    "Friday": ["7 AM–7 PM"],
    "Monday": ["7 AM–7 PM"],
    "Saturday": ["7 AM–7 PM"],
    "Sunday": ["Closed"],
    "Thursday": ["7 AM–7 PM"],
    "Tuesday": ["7 AM–7 PM"],
    "Wednesday": ["7 AM–7 PM"]
  },
  "user_reviews": [
    {
      "Name": "Usama Chaudhry",
      "Rating": 5,
      "text_original": "I had the opportunity to work with Advocate Ammar from Integrity Law Associates during a very difficult time... handling the matter with exceptional professionalism and dedication.",
      "published_at": "2026-03-07T09:05:33.632193Z"
    }
  ]
}

const b = computed(() => live.value || embedded)

// Helper for strings
const clean = (val: unknown) => (typeof val === 'string' ? val.trim() : '')
const hasVal = (val: unknown) => !!clean(val) && clean(val).toLowerCase() !== 'n/a'

/**
 * SEO & SCHEMA
 */
const bizName = computed(() => b.value?.title || 'Integrity Law Associates')
const bizCity = computed(() => b.value?.complete_address?.city || 'Lahore')
const bizCategory = computed(() => b.value?.category || 'Civil Law Attorney')

useSeoMeta({
  title: `${bizName.value} | Expert Legal Services in ${bizCity.value}`,
  description: `Integrity Law Associates offers professional legal services in ${bizCity.value}. Specializing in Civil Law, Family Law, and Real Estate with a 5.0 rating based on ${b.value?.review_count || 0} reviews.`,
  ogTitle: bizName.value,
  ogDescription: `Professional legal advocacy and consulting in ${bizCity.value}. Dedicated to justice and integrity.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useSchemaOrg([
  defineLocalBusiness({
    name: bizName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longtitude || b.value?.longitude
    },
    telephone: b.value?.phone,
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count
  })
])

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

/**
 * STATE & LOGIC
 */
const isMenuOpen = ref(false)
const today = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Location', to: '#location' },
  { label: 'Contact', to: '#contact' }
]

// Contact Form State
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive({ name: '', email: '', message: '' })

const validateForm = () => {
  let valid = true
  formErrors.name = !form.name.trim() ? 'Name is required' : ''
  formErrors.email = !/^\S+@\S+\.\S+$/.test(form.email) ? 'Valid email required' : ''
  formErrors.message = !form.message.trim() ? 'Message is required' : ''
  
  if (formErrors.name || formErrors.email || formErrors.message) valid = false
  return valid
}

const handleContact = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }
  
  if (!validateForm()) return

  formStatus.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\nEmail: ${form.email}\nPhone: ${form.phone || 'N/A'}\n\nMessage:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${b.value?.phone ? 'integritylawlahore@gmail.com' : ''}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

/**
 * IMAGES & VISUALS
 */
const stockHero = "https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=2070&auto=format&fit=crop" // Professional Law Scale
const stockConsult = "https://images.unsplash.com/photo-1505664194779-8beaceb93744?q=80&w=2070&auto=format&fit=crop" // Law Office
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-amber-100" style="--brand: #0f172a; --brand-dark: #1e293b; --brand-soft: #f8fafc; --brand-ink: #b45309;">
    
    <!-- Accessibility: Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 border border-slate-200 rounded-md shadow-lg">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white font-bold text-xl">I</div>
          <span class="font-bold text-xl tracking-tight text-slate-900">{{ bizName }}</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden lg:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <UButton 
            :to="`tel:${b?.phone}`" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6"
          >
            Consult Now
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          class="lg:hidden p-2 text-slate-600"
          @click="isMenuOpen = !isMenuOpen"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </div>

      <!-- Mobile Menu Overlay -->
      <Transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in" 
        leave-from-class="opacity-100 translate-y-0" 
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="lg:hidden absolute top-20 left-0 w-full bg-white border-b border-slate-100 shadow-xl p-6 space-y-4">
          <a 
            v-for="link in navLinks" 
            :key="link.to" 
            :href="link.to" 
            class="block text-lg font-medium text-slate-700 py-2 border-b border-slate-50"
            @click="isMenuOpen = false"
          >
            {{ link.label }}
          </a>
          <div class="pt-4">
            <UButton block size="xl" :to="`tel:${b?.phone}`" class="bg-(--brand) text-white font-bold">
              Call Now: {{ b?.phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative min-h-[85vh] flex items-center overflow-hidden bg-slate-900">
        <div class="absolute inset-0 opacity-40">
          <img 
            :src="b?.thumbnail || stockHero" 
            class="w-full h-full object-cover" 
            alt="Law office background"
            fetchpriority="high"
            loading="eager"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-r from-slate-950 via-slate-900/80 to-transparent"></div>
        </div>
        
        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 py-20 lg:py-32 grid lg:grid-cols-2 gap-12 items-center">
          <div class="max-w-2xl space-y-8 animate-in fade-in slide-in-from-left-8 duration-1000">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-amber-500/10 border border-amber-500/20 rounded-full text-amber-500 text-sm font-semibold">
              <UIcon name="i-lucide-shield-check" class="size-4" />
              <span>Expert Legal Advocacy in {{ bizCity }}</span>
            </div>
            
            <h1 class="text-4xl sm:text-6xl font-extrabold text-white leading-[1.1] text-pretty">
              Comprehensive Legal Solutions with <span class="text-amber-500 underline decoration-amber-500/30 decoration-4 underline-offset-8">Unwavering Integrity</span>
            </h1>
            
            <p class="text-xl text-slate-300 leading-relaxed text-balance">
              Providing expert counsel across civil, family, and real estate law. Dedicated to protecting your rights with professional diligence and deep legal expertise.
            </p>

            <div class="flex flex-col sm:flex-row items-center gap-4">
              <UButton 
                size="xl" 
                class="w-full sm:w-auto bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold px-8 py-4 rounded-xl shadow-lg transition-transform hover:-translate-y-1"
                :to="`tel:${b?.phone}`"
              >
                Schedule a Consultation
              </UButton>
              <UButton 
                size="xl" 
                variant="outline" 
                class="w-full sm:w-auto text-white border-white/20 hover:bg-white/10 font-bold px-8 py-4 rounded-xl"
                href="#services"
              >
                Our Practice Areas
              </UButton>
            </div>

            <!-- Trust Signals -->
            <div v-if="b?.review_rating" class="flex items-center gap-6 pt-4 border-t border-white/10">
              <div class="flex flex-col">
                <div class="flex items-center gap-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 text-amber-500 fill-amber-500" />
                </div>
                <span class="text-white font-bold mt-1">5.0 Perfect Rating</span>
              </div>
              <div class="h-10 w-px bg-white/10"></div>
              <div class="flex flex-col">
                <span class="text-white font-bold text-xl">{{ b?.review_count }}+</span>
                <span class="text-slate-400 text-sm uppercase tracking-wider">Satisfied Clients</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Grid -->
      <section class="bg-white -mt-12 relative z-10 max-w-6xl mx-auto px-4 sm:px-6">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-px bg-slate-100 rounded-2xl overflow-hidden shadow-2xl border border-slate-100">
          <div class="bg-white p-6 sm:p-8 flex flex-col items-center text-center group transition-colors hover:bg-slate-50">
            <UIcon name="i-lucide-gavel" class="size-8 text-amber-600 mb-4" />
            <span class="text-sm text-slate-500 font-medium mb-1">Practice</span>
            <span class="font-bold text-slate-900">Civil & Family</span>
          </div>
          <div class="bg-white p-6 sm:p-8 flex flex-col items-center text-center group transition-colors hover:bg-slate-50">
            <UIcon name="i-lucide-map-pin" class="size-8 text-amber-600 mb-4" />
            <span class="text-sm text-slate-500 font-medium mb-1">Location</span>
            <span class="font-bold text-slate-900">{{ bizCity }}, PK</span>
          </div>
          <div class="bg-white p-6 sm:p-8 flex flex-col items-center text-center group transition-colors hover:bg-slate-50">
            <UIcon name="i-lucide-clock" class="size-8 text-amber-600 mb-4" />
            <span class="text-sm text-slate-500 font-medium mb-1">Availability</span>
            <span class="font-bold text-slate-900">Mon-Sat</span>
          </div>
          <div class="bg-white p-6 sm:p-8 flex flex-col items-center text-center group transition-colors hover:bg-slate-50">
            <UIcon name="i-lucide-languages" class="size-8 text-amber-600 mb-4" />
            <span class="text-sm text-slate-500 font-medium mb-1">Services</span>
            <span class="font-bold text-slate-900">Eng & Urdu</span>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="absolute -top-4 -left-4 size-24 bg-amber-100 rounded-full blur-3xl -z-10 opacity-60"></div>
              <img 
                :src="stockConsult" 
                class="rounded-3xl shadow-2xl w-full aspect-4/3 object-cover" 
                alt="Lawyers consultation"
                loading="lazy"
              />
              <div class="absolute -bottom-8 -right-8 bg-(--brand) p-8 rounded-2xl shadow-xl hidden md:block">
                <p class="text-white text-3xl font-bold italic">"Professionalism and dedication from day one."</p>
                <p class="text-amber-500 font-medium mt-2">— Usama C., Client</p>
              </div>
            </div>
            
            <div class="space-y-6">
              <h2 class="text-sm font-bold tracking-widest text-amber-600 uppercase">Our Firm</h2>
              <h3 class="text-4xl font-extrabold text-slate-900 leading-tight">Dedicated Legal Advocacy Rooted in Integrity</h3>
              <p class="text-lg text-slate-600 leading-relaxed">
                Integrity Law Associates is a premier legal practice located in Lahore, Pakistan. We pride ourselves on delivering timely, ethical, and highly professional solutions to complex legal matters. Our team is led by seasoned legal minds who understand that every case demands a personalized and meticulous approach.
              </p>
              <p class="text-lg text-slate-600 leading-relaxed">
                Specializing in <span class="font-semibold text-slate-900">Civil Law, Family Disputes, and Real Estate litigation</span>, we are committed to excellence. Our clients frequently highlight our outstanding drafting skills and our ability to navigate even the most challenging cases, including those with international complexities.
              </p>
              <div class="grid grid-cols-2 gap-4 pt-6">
                <div class="flex items-start gap-3">
                  <div class="mt-1 bg-amber-100 p-1 rounded-full"><UIcon name="i-lucide-check" class="size-4 text-amber-600" /></div>
                  <span class="font-bold text-slate-800">Knowledgeable Team</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 bg-amber-100 p-1 rounded-full"><UIcon name="i-lucide-check" class="size-4 text-amber-600" /></div>
                  <span class="font-bold text-slate-800">Approachability</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 bg-amber-100 p-1 rounded-full"><UIcon name="i-lucide-check" class="size-4 text-amber-600" /></div>
                  <span class="font-bold text-slate-800">Timely Delivery</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 bg-amber-100 p-1 rounded-full"><UIcon name="i-lucide-check" class="size-4 text-amber-600" /></div>
                  <span class="font-bold text-slate-800">Client-Centric Focus</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Practice Areas -->
      <section id="services" class="py-24 bg-(--brand-soft) scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-sm font-bold tracking-widest text-amber-600 uppercase">Areas of Expertise</h2>
            <h3 class="text-4xl font-extrabold text-slate-900">How We Can Assist You</h3>
            <p class="text-slate-600 text-lg">We provide expert representation across multiple legal sectors, ensuring our clients receive comprehensive support for their specific needs.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="cat in b?.categories?.slice(0, 6)" :key="cat" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-xl transition-shadow group">
              <div class="size-14 bg-slate-50 rounded-xl flex items-center justify-center mb-6 group-hover:bg-amber-50 transition-colors">
                <UIcon name="i-lucide-briefcase" class="size-8 text-amber-600" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-4">{{ cat }}</h4>
              <p class="text-slate-600 leading-relaxed">
                Expert legal advice and representation focused on securing the best possible outcome for your {{ cat.toLowerCase() }} matters.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Selected Reviews -->
      <section id="reviews" class="py-24 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-8 mb-16">
            <div class="max-w-2xl space-y-4">
              <h2 class="text-sm font-bold tracking-widest text-amber-600 uppercase">Client Testimonials</h2>
              <h3 class="text-4xl font-extrabold text-slate-900">Trusted by the Community</h3>
              <p class="text-slate-600 text-lg">Our 5.0-star rating is a testament to our commitment to every client's success. Here is what our clients have to say about our legal services.</p>
            </div>
            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100 flex items-center gap-4">
              <div class="text-4xl font-black text-slate-900">5.0</div>
              <div>
                <div class="flex items-center gap-0.5 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-500" />
                </div>
                <p class="text-sm text-slate-500 font-medium">Average Rating ({{ b?.review_count }} Reviews)</p>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b?.user_reviews?.slice(0, 6)" :key="review.review_id" class="bg-white p-8 rounded-2xl border border-slate-100 flex flex-col h-full">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <p class="font-bold text-slate-900 leading-tight">{{ review.Name || 'Verified Client' }}</p>
                  <p class="text-xs text-slate-500">{{ review.When || 'Recently' }}</p>
                </div>
              </div>
              <div class="flex items-center gap-0.5 text-amber-500 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
              </div>
              <p class="text-slate-600 leading-relaxed italic grow line-clamp-6">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-Page CTA -->
      <section class="py-20 bg-(--brand) relative overflow-hidden">
        <div class="absolute inset-0 opacity-10">
          <div class="absolute top-0 right-0 size-96 bg-amber-500 rounded-full blur-[120px]"></div>
          <div class="absolute bottom-0 left-0 size-96 bg-blue-500 rounded-full blur-[120px]"></div>
        </div>
        <div class="relative max-w-5xl mx-auto px-4 sm:px-6 text-center space-y-10">
          <h2 class="text-3xl sm:text-5xl font-extrabold text-white leading-tight">Need Reliable Legal Guidance in Lahore?</h2>
          <p class="text-xl text-slate-300 max-w-3xl mx-auto">Our experts are ready to provide the professional support your case deserves. Reach out today for an initial consultation.</p>
          <div class="flex flex-col sm:flex-row justify-center gap-6">
            <UButton size="xl" :to="`tel:${b?.phone}`" class="bg-amber-500 hover:bg-amber-600 text-slate-900 font-bold px-10 py-5 rounded-full shadow-2xl">
              Call Now: {{ b?.phone }}
            </UButton>
            <UButton size="xl" variant="outline" href="#contact" class="text-white border-white/30 hover:bg-white/10 font-bold px-10 py-5 rounded-full">
              Send a Message
            </UButton>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section id="location" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid lg:grid-cols-2 gap-16">
            <div class="space-y-8">
              <div class="space-y-4">
                <h2 class="text-sm font-bold tracking-widest text-amber-600 uppercase">Find Us</h2>
                <h3 class="text-4xl font-extrabold text-slate-900">Our Office in Lahore</h3>
                <p class="text-slate-600 text-lg">We are conveniently located on Lawyers' Lane in Mozang Chungi. Our doors are open for legal consultations from Monday to Saturday.</p>
              </div>

              <div class="space-y-6">
                <div class="flex gap-4 p-6 bg-slate-50 rounded-2xl border border-slate-100">
                  <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-amber-600" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Address</h4>
                    <p class="text-slate-600 leading-relaxed">{{ b?.address }}</p>
                  </div>
                </div>

                <div class="p-6 bg-slate-50 rounded-2xl border border-slate-100">
                  <div class="flex items-center gap-4 mb-6">
                    <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="size-6 text-amber-600" />
                    </div>
                    <h4 class="font-bold text-slate-900">Working Hours</h4>
                  </div>
                  <div class="space-y-3">
                    <div 
                      v-for="(hours, day) in b?.open_hours" 
                      :key="day" 
                      class="flex justify-between items-center py-1 border-b border-slate-200/50 last:border-0"
                      :class="{'font-bold text-slate-900': day === today}"
                    >
                      <span class="text-sm">{{ day }}</span>
                      <span class="text-sm" :class="hours[0] === 'Closed' ? 'text-red-500' : 'text-slate-600'">
                        {{ hours[0] }}
                      </span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="relative min-h-[400px] bg-slate-100 rounded-3xl overflow-hidden shadow-inner border border-slate-200">
              <iframe
                v-if="b?.latitude && (b?.longtitude || b?.longitude)"
                class="absolute inset-0 w-full h-full grayscale-[0.2]"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_YOUR_KEY_OR_USE_IFRAME_PLACE_URL&q=${encodeURIComponent(b.address)}`"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
              <div v-else class="absolute inset-0 flex flex-col items-center justify-center p-12 text-center space-y-4">
                <UIcon name="i-lucide-map" class="size-16 text-slate-300" />
                <p class="text-slate-500 font-medium">Map view not available. Visit us at Lawyers' Lane, Lahore.</p>
                <UButton color="gray" variant="solid" :href="b?.link" target="_blank">Open Google Maps</UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-950 text-white scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 relative">
          <div class="grid lg:grid-cols-5 gap-16">
            <div class="lg:col-span-2 space-y-12">
              <div class="space-y-4">
                <h2 class="text-sm font-bold tracking-widest text-amber-500 uppercase">Contact Us</h2>
                <h3 class="text-4xl font-extrabold leading-tight">Start Your Legal Journey Today</h3>
                <p class="text-slate-400 text-lg">Whether you have a query about a civil matter or need urgent family law assistance, our team is here to provide the support you need.</p>
              </div>

              <div class="space-y-8">
                <div class="flex items-center gap-6">
                  <div class="size-14 bg-white/5 rounded-full flex items-center justify-center shrink-0 border border-white/10">
                    <UIcon name="i-lucide-phone" class="size-6 text-amber-500" />
                  </div>
                  <div>
                    <p class="text-sm text-slate-400 font-medium">Call for Consultation</p>
                    <a :href="`tel:${b?.phone}`" class="text-2xl font-bold hover:text-amber-500 transition-colors">{{ b?.phone }}</a>
                  </div>
                </div>
                
                <div class="flex items-center gap-6">
                  <div class="size-14 bg-white/5 rounded-full flex items-center justify-center shrink-0 border border-white/10">
                    <UIcon name="i-lucide-mail" class="size-6 text-amber-500" />
                  </div>
                  <div>
                    <p class="text-sm text-slate-400 font-medium">Email Enquiries</p>
                    <p class="text-xl font-bold">integritylawlahore@gmail.com</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-3">
              <div class="bg-white rounded-3xl p-8 sm:p-10 shadow-2xl">
                <form @submit.prevent="handleContact" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" name="website" tabindex="-1" autocomplete="off">
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-900">Your Full Name</label>
                      <input 
                        v-model="form.name" 
                        id="name" 
                        type="text" 
                        required
                        maxlength="100"
                        class="w-full bg-slate-50 border-slate-200 rounded-xl px-4 py-3 text-slate-900 focus:ring-2 focus:ring-amber-500 focus:border-amber-500 outline-none transition-all placeholder:text-slate-400"
                        placeholder="John Doe"
                        :aria-invalid="!!formErrors.name"
                      >
                      <p v-if="formErrors.name" class="text-xs text-red-500 font-medium">{{ formErrors.name }}</p>
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-900">Email Address</label>
                      <input 
                        v-model="form.email" 
                        id="email" 
                        type="email" 
                        required
                        maxlength="254"
                        class="w-full bg-slate-50 border-slate-200 rounded-xl px-4 py-3 text-slate-900 focus:ring-2 focus:ring-amber-500 focus:border-amber-500 outline-none transition-all placeholder:text-slate-400"
                        placeholder="john@example.com"
                        :aria-invalid="!!formErrors.email"
                      >
                      <p v-if="formErrors.email" class="text-xs text-red-500 font-medium">{{ formErrors.email }}</p>
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-900">How can we help you?</label>
                    <textarea 
                      v-model="form.message" 
                      id="message" 
                      rows="4" 
                      required
                      maxlength="2000"
                      class="w-full bg-slate-50 border-slate-200 rounded-xl px-4 py-3 text-slate-900 focus:ring-2 focus:ring-amber-500 focus:border-amber-500 outline-none transition-all placeholder:text-slate-400 resize-none"
                      placeholder="Briefly describe your legal matter..."
                      :aria-invalid="!!formErrors.message"
                    ></textarea>
                    <p v-if="formErrors.message" class="text-xs text-red-500 font-medium">{{ formErrors.message }}</p>
                  </div>

                  <div class="pt-2">
                    <UButton 
                      type="submit" 
                      block 
                      size="xl" 
                      class="bg-amber-500 hover:bg-amber-600 text-slate-900 font-bold py-4 rounded-xl shadow-xl transition-all"
                      :disabled="formStatus === 'sending'"
                    >
                      {{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Legal Enquiry' }}
                    </UButton>
                    <p class="text-center text-xs text-slate-500 mt-4">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 bg-green-50 border border-green-200 rounded-xl text-green-800 text-sm font-medium animate-in fade-in" aria-live="polite">
                    <div class="flex items-center gap-2">
                      <UIcon name="i-lucide-check-circle" class="size-5" />
                      <span>Your email app should have opened. If it did not, please contact us directly.</span>
                    </div>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="bg-white border-t border-slate-100 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6">
        <div class="grid md:grid-cols-4 gap-12">
          <div class="md:col-span-2 space-y-6">
            <div class="flex items-center gap-2">
              <div class="size-8 bg-(--brand) rounded flex items-center justify-center text-white font-bold">I</div>
              <span class="font-bold text-xl tracking-tight">{{ bizName }}</span>
            </div>
            <p class="text-slate-500 max-w-sm leading-relaxed">
              A trusted legal firm in Lahore providing dedicated and ethical representation across multiple practice areas including civil, family, and real estate law.
            </p>
          </div>
          
          <div class="space-y-6">
            <h4 class="font-bold text-slate-900">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="text-slate-500 hover:text-amber-600 transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div class="space-y-6">
            <h4 class="font-bold text-slate-900">Visit Us</h4>
            <p class="text-slate-500 text-sm leading-relaxed">
              {{ b?.complete_address?.street }},<br>
              {{ b?.complete_address?.borough }},<br>
              {{ b?.complete_address?.city }}, {{ b?.complete_address?.postal_code }}
            </p>
            <p class="text-slate-900 font-bold">{{ b?.phone }}</p>
          </div>
        </div>

        <div class="mt-16 pt-8 border-t border-slate-50 flex flex-col md:flex-row justify-between items-center gap-4 text-slate-400 text-xs">
          <p>© {{ new Date().getFullYear() }} {{ bizName }}. All rights reserved.</p>
          <p>Professional Legal Counsel | Lahore, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div v-if="b?.phone" class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-slate-100 p-4 z-40 pb-[env(safe-area-inset-bottom)] flex gap-4">
      <UButton 
        block 
        size="lg" 
        class="bg-(--brand) text-white font-bold basis-1/2"
        :to="`tel:${b?.phone}`"
      >
        <UIcon name="i-lucide-phone" class="mr-2" /> Call
      </UButton>
      <UButton 
        block 
        size="lg" 
        variant="outline"
        class="border-slate-200 text-slate-900 font-bold basis-1/2"
        :href="b?.link"
        target="_blank"
      >
        <UIcon name="i-lucide-map-pin" class="mr-2" /> Directions
      </UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth {
  scroll-behavior: smooth;
}

@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slide-in-from-left-8 {
  from { transform: translateX(-2rem); }
  to { transform: translateX(0); }
}

.animate-in {
  animation-duration: 1s;
  animation-fill-mode: both;
}

.fade-in {
  animation-name: fade-in;
}

.slide-in-from-left-8 {
  animation-name: slide-in-from-left-8;
}

@media (prefers-reduced-motion: reduce) {
  .animate-in {
    animation: none;
  }
}
</style>
