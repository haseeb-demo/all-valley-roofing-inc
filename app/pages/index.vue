<script setup lang="ts">
/**
 * All Valley Roofing Inc. - Landing Page
 * 
 * Business: All Valley Roofing Inc.
 * Category: Roofing contractor
 * Location: Fresno, CA
 * 
 * Technical: Nuxt 4, Vue 3, Tailwind CSS v4, Nuxt UI Primitives
 */

// 1. Data Fetching & Normalization
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source for business facts
const b = computed(() => live.value || null)

// 2. Helpers & Utilities
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

const businessName = computed(() => cleanString(b.value?.title) || 'All Valley Roofing Inc.')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Fresno')
const category = computed(() => cleanString(b.value?.category) || 'Roofing contractor')
const phone = computed(() => cleanString(b.value?.phone))
const email = computed(() => b.value?.emails?.[0] || 'info@allvalleyroofing.com') // Fallback for mailto

// 3. UI State
const isMobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formData = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  // Safe day access after mounting to avoid hydration mismatch
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// 4. SEO & Metadata
useSeoMeta({
  title: `${businessName.value} | Professional ${category.value} in ${city.value}`,
  description: `Looking for a ${category.value} in ${city.value}? ${businessName.value} offers expert roofing solutions. Serving Fresno and surrounding areas 24/7.`,
  ogTitle: `${businessName.value} | Roofing Services in ${city.value}`,
  ogDescription: `Reliable roofing contractor in ${city.value}, California. Get your roof inspected or repaired by professionals.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

definePageMeta({
  colorMode: 'light'
})

// Mandatory OG Images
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
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: b.value?.latitude && (b.value?.longitude || b.value?.longtitude) ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude || b.value.longtitude
    } : undefined,
    telephone: phone.value,
    url: b.value?.web_site || undefined,
    image: b.value?.thumbnail || undefined,
    priceRange: b.value?.price_range || undefined,
    aggregateRating: b.value?.review_rating ? {
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined
  })
])

// 6. Contact Logic
const handleSubmit = () => {
  if (formData.website) {
    // Honeypot hit
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${formData.name} via website`)
  const body = encodeURIComponent(
    `Name: ${formData.name}\n` +
    `Email: ${formData.email}\n` +
    `Phone: ${formData.phone || 'Not provided'}\n\n` +
    `Message:\n${formData.message}`
  )
  
  const mailtoUrl = `mailto:${email.value}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// 7. Navigation Links
const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Contact', to: '#contact' }
]

// 8. Reviews Deduplication
const allReviews = computed(() => {
  const primary = safeArray(b.value?.user_reviews)
  const extended = safeArray(b.value?.user_reviews_extended)
  const combined = [...primary, ...extended]
  const seen = new Set()
  return combined.filter(r => {
    if (!r.review_id || seen.has(r.review_id)) return false
    seen.add(r.review_id)
    return !!(r.text_original || r.text_translated || r.Description)
  }).slice(0, 6)
})

// 9. Gallery Logic
const galleryImages = computed(() => {
  const imgs = safeArray(b.value?.images)
  const thumb = b.value?.thumbnail
  const results = [...imgs]
  if (thumb && !results.includes(thumb)) results.push(thumb)
  return results.slice(0, 9)
})
</script>

<template>
  <div class="min-h-dvh bg-white font-sans text-slate-900 scroll-smooth isolate" 
       style="--brand: #2563eb; --brand-dark: #1d4ed8; --brand-soft: #eff6ff; --brand-ink: #1e40af;">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 w-full border-b border-slate-100 bg-white/95 backdrop-blur-md">
      <nav class="mx-auto flex max-items-center justify-between px-4 py-4 max-w-7xl" aria-label="Global">
        <div class="flex lg:flex-1">
          <a href="#" class="-m-1.5 p-1.5 text-xl font-bold tracking-tight text-slate-900 flex items-center gap-2">
            <UIcon name="i-lucide-house" class="size-6 text-(--brand)" />
            <span>{{ businessName }}</span>
          </a>
        </div>
        
        <!-- Desktop Nav -->
        <div class="hidden lg:flex lg:gap-x-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" 
             class="text-sm font-semibold leading-6 text-slate-600 hover:text-(--brand) transition-colors">
            {{ link.label }}
          </a>
        </div>

        <div class="hidden lg:flex lg:flex-1 lg:justify-end">
          <UButton v-if="phone" :to="`tel:${phone}`" color="blue" size="md" class="bg-(--brand) hover:bg-(--brand-dark)">
            Call Now
          </UButton>
          <UButton v-else-if="b?.order_online?.[0]?.link" :to="b.order_online[0].link" color="blue" size="md" class="bg-(--brand) hover:bg-(--brand-dark)">
            Contact Us
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <div class="flex lg:hidden">
          <button type="button" @click="isMobileMenuOpen = !isMobileMenuOpen"
                  class="-m-2.5 inline-flex items-center justify-center rounded-md p-2.5 text-slate-700"
                  :aria-expanded="isMobileMenuOpen">
            <span class="sr-only">Open main menu</span>
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </nav>

      <!-- Mobile Menu Panel -->
      <Transition 
        enter-active-class="transition duration-150 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-100 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMobileMenuOpen" class="lg:hidden border-b border-slate-100 bg-white">
          <div class="space-y-1 px-4 pb-6 pt-2">
            <a v-for="link in navLinks" :key="link.to" :href="link.to"
               @click="isMobileMenuOpen = false"
               class="block rounded-lg px-3 py-2 text-base font-semibold leading-7 text-slate-900 hover:bg-slate-50">
              {{ link.label }}
            </a>
            <div class="mt-4 px-3">
              <UButton v-if="phone" :to="`tel:${phone}`" block color="blue" size="lg" class="bg-(--brand) hover:bg-(--brand-dark)">
                Call Now
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative isolate overflow-hidden pt-14 sm:pt-20">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="mx-auto max-w-2xl lg:mx-0 lg:max-w-xl lg:flex-shrink-0 lg:pt-8">
            <div class="mt-24 sm:mt-32 lg:mt-16">
              <UBadge v-if="category" variant="soft" color="blue" size="lg" class="rounded-full px-4 text-(--brand-ink) bg-(--brand-soft)">
                {{ category }}
              </UBadge>
            </div>
            <h1 class="mt-6 text-4xl font-bold tracking-tight text-slate-900 sm:text-6xl text-balance">
              {{ businessName }}
            </h1>
            <p class="mt-6 text-lg leading-8 text-slate-600 text-pretty">
              Quality roofing solutions you can trust in Fresno and Central Valley. 
              From emergency repairs to complete installations, we protect what matters most.
            </p>
            <div class="mt-10 flex items-center gap-x-6">
              <UButton size="xl" :to="b?.order_online?.[0]?.link || '#contact'" 
                       class="bg-(--brand) hover:bg-(--brand-dark) px-8 shadow-md">
                Get a Free Estimate
              </UButton>
              <a href="#services" class="text-sm font-semibold leading-6 text-slate-900 hover:text-(--brand)">
                Our Services <span aria-hidden="true">→</span>
              </a>
            </div>
            
            <!-- Rating Preview -->
            <div v-if="b?.review_rating" class="mt-12 flex items-center gap-x-4 border-t border-slate-100 pt-8">
              <div class="flex gap-x-1 text-yellow-400">
                <UIcon v-for="i in 5" :key="i" 
                       :name="i <= Math.floor(b.review_rating) ? 'i-lucide-star' : 'i-lucide-star-half'" 
                       class="size-5 fill-current" />
              </div>
              <span class="text-sm font-medium text-slate-600">
                {{ b.review_rating }}/5 stars based on {{ b.review_count }} reviews
              </span>
            </div>
          </div>
          
          <!-- Hero Image -->
          <div class="mx-auto mt-16 flex max-w-2xl sm:mt-24 lg:ml-10 lg:mr-0 lg:mt-0 lg:max-w-none lg:flex-none xl:ml-32">
            <div class="max-w-3xl flex-none sm:max-w-5xl lg:max-w-none">
              <div class="relative rounded-2xl bg-slate-100 p-2 shadow-2xl ring-1 ring-slate-200 lg:-m-4 lg:rounded-3xl lg:p-4">
                <img src="https://images.unsplash.com/photo-1633052877547-4139bdccb01d?auto=format&fit=crop&q=80&w=1200" 
                     alt="Professional roofing installation in a residential neighborhood"
                     class="w-[76rem] rounded-xl shadow-xl ring-1 ring-slate-200 lg:rounded-2xl"
                     loading="eager"
                     fetchpriority="high"
                     decoding="async"
                     referrerpolicy="no-referrer" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="mx-auto grid max-w-2xl grid-cols-1 gap-8 lg:mx-0 lg:max-w-none lg:grid-cols-3">
            <div class="flex flex-col gap-y-4 rounded-2xl bg-slate-50 p-8">
              <UIcon name="i-lucide-clock" class="size-8 text-(--brand)" />
              <h3 class="text-lg font-bold text-slate-900 tracking-tight">Available 24/7</h3>
              <p class="text-slate-600 leading-relaxed">
                Roofing emergencies don't wait for business hours. We're available round the clock to secure your property.
              </p>
            </div>
            <div class="flex flex-col gap-y-4 rounded-2xl bg-slate-50 p-8">
              <UIcon name="i-lucide-map-pin" class="size-8 text-(--brand)" />
              <h3 class="text-lg font-bold text-slate-900 tracking-tight">Locally Operated</h3>
              <p class="text-slate-600 leading-relaxed">
                Proudly serving Fresno and the surrounding Central Valley communities with professional roofing expertise.
              </p>
            </div>
            <div class="flex flex-col gap-y-4 rounded-2xl bg-slate-50 p-8">
              <UIcon name="i-lucide-shield-check" class="size-8 text-(--brand)" />
              <h3 class="text-lg font-bold text-slate-900 tracking-tight">Fully Accessible</h3>
              <p class="text-slate-600 leading-relaxed">
                Our facilities are wheelchair accessible with dedicated parking to ensure a welcoming environment for all.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 sm:py-32 bg-slate-50 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Expert Roofing in Central California</h2>
              <p class="mt-6 text-lg leading-8 text-slate-600 text-pretty">
                All Valley Roofing Inc. is a leading roofing contractor based in Fresno. We specialize in providing durable, high-quality roofing solutions for residential and commercial properties. Our team is dedicated to professional craftsmanship and reliable service.
              </p>
              <div class="mt-10 grid grid-cols-1 gap-6 sm:grid-cols-2">
                <div v-if="b?.about?.[0]?.options" class="flex flex-col gap-2">
                  <h4 class="font-bold text-slate-900">Amenities</h4>
                  <ul class="space-y-2">
                    <li v-for="opt in b.about[0].options.filter(o => o.enabled)" :key="opt.name" class="flex items-center gap-2 text-sm text-slate-600">
                      <UIcon name="i-lucide-check" class="size-4 text-green-600" />
                      {{ opt.name }}
                    </li>
                  </ul>
                </div>
                <div class="flex flex-col gap-2">
                  <h4 class="font-bold text-slate-900">Service Area</h4>
                  <p class="text-sm text-slate-600">Fresno, CA and surrounding Central Valley regions.</p>
                </div>
              </div>
            </div>
            <div class="relative">
              <div class="aspect-square rounded-2xl bg-slate-200 overflow-hidden shadow-xl ring-1 ring-slate-300">
                <img src="https://images.unsplash.com/photo-1517048676732-d65bc937f952?auto=format&fit=crop&q=80&w=1200" 
                     alt="A team of professionals collaborating on a project"
                     class="w-full h-full object-cover"
                     loading="lazy" />
              </div>
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-xl shadow-lg border border-slate-100 hidden sm:block">
                <p class="text-4xl font-bold text-(--brand)">24/7</p>
                <p class="text-sm text-slate-500 uppercase tracking-wider font-semibold">Service Available</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 sm:py-32 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-base font-semibold leading-7 text-(--brand-ink)">Our Expertise</h2>
            <p class="mt-2 text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Full-Service Roofing Solutions</p>
          </div>
          
          <div class="mx-auto mt-16 max-w-2xl sm:mt-20 lg:mt-24 lg:max-w-none">
            <dl class="grid max-w-xl grid-cols-1 gap-x-8 gap-y-16 lg:max-w-none lg:grid-cols-3">
              <div class="flex flex-col">
                <dt class="flex items-center gap-x-3 text-lg font-bold leading-7 text-slate-900">
                  <UIcon name="i-lucide-wrench" class="size-5 text-(--brand)" />
                  Roof Repairs
                </dt>
                <dd class="mt-4 flex flex-auto flex-col text-base leading-7 text-slate-600">
                  <p class="flex-auto">Professional leak detection and repair to prevent further water damage. Our team handles everything from tile replacement to emergency patching.</p>
                </dd>
              </div>
              <div class="flex flex-col">
                <dt class="flex items-center gap-x-3 text-lg font-bold leading-7 text-slate-900">
                  <UIcon name="i-lucide-house-plus" class="size-5 text-(--brand)" />
                  New Installations
                </dt>
                <dd class="mt-4 flex flex-auto flex-col text-base leading-7 text-slate-600">
                  <p class="flex-auto">Complete roof replacements using high-quality materials designed to withstand the California heat and provide long-lasting protection.</p>
                </dd>
              </div>
              <div class="flex flex-col">
                <dt class="flex items-center gap-x-3 text-lg font-bold leading-7 text-slate-900">
                  <UIcon name="i-lucide-clipboard-list" class="size-5 text-(--brand)" />
                  Inspections
                </dt>
                <dd class="mt-4 flex flex-auto flex-col text-base leading-7 text-slate-600">
                  <p class="flex-auto">Comprehensive roof assessments for homeowners and property managers. We provide detailed reports on the current state of your roofing system.</p>
                </dd>
              </div>
            </dl>
          </div>
          
          <div class="mt-16 text-center">
            <UButton v-if="b?.order_online?.[0]?.link" :to="b.order_online[0].link" size="xl" class="bg-(--brand) hover:bg-(--brand-dark)">
              Book a Service Appointment
            </UButton>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-24 sm:py-32 bg-slate-50">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900">Project Gallery</h2>
            <p class="mt-4 text-lg leading-8 text-slate-600">Actual work and local sightings of All Valley Roofing Inc.</p>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 lg:gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" 
                 class="aspect-[4/3] rounded-xl bg-slate-200 overflow-hidden shadow-md ring-1 ring-slate-200 group">
              <img :src="img" 
                   :alt="`Roofing project image ${idx + 1}`" 
                   class="w-full h-full object-cover transition duration-300 group-hover:scale-105"
                   loading="lazy"
                   referrerpolicy="no-referrer"
                   @error="(e) => (e.target as HTMLImageElement).style.display = 'none'" />
            </div>
          </div>
          <p class="mt-8 text-center text-sm text-slate-400 italic">Images may include customer submissions and street views.</p>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 sm:py-32 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900">Customer Feedback</h2>
            <div v-if="b?.review_rating" class="mt-4 flex flex-col items-center gap-2">
              <div class="flex gap-x-1 text-yellow-400">
                <UIcon v-for="i in 5" :key="i" 
                       :name="i <= Math.floor(b.review_rating) ? 'i-lucide-star' : 'i-lucide-star-half'" 
                       class="size-6 fill-current" />
              </div>
              <p class="text-lg font-semibold text-slate-700">{{ b.review_rating }} out of 5 based on {{ b.review_count }} reviews</p>
            </div>
          </div>

          <div class="mx-auto grid max-w-2xl grid-cols-1 gap-8 lg:mx-0 lg:max-w-none lg:grid-cols-3">
            <div v-for="review in allReviews" :key="review.review_id" 
                 class="flex flex-col justify-between rounded-2xl bg-white p-8 shadow-sm ring-1 ring-slate-200">
              <div>
                <div class="flex items-center gap-x-1 text-yellow-400 mb-4">
                  <UIcon v-for="i in 5" :key="i" 
                         :name="i <= review.Rating ? 'i-lucide-star' : 'i-lucide-star-half'" 
                         class="size-4 fill-current" />
                </div>
                <blockquote class="text-slate-700 leading-relaxed italic line-clamp-6">
                  "{{ review.text_original || review.text_translated || review.Description }}"
                </blockquote>
              </div>
              <div class="mt-8 flex items-center gap-x-4 border-t border-slate-50 pt-6">
                <UAvatar v-if="review.ProfilePicture" :src="review.ProfilePicture" :alt="review.Name" size="sm" />
                <div v-else class="size-8 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center text-xs font-bold uppercase">
                  {{ review.Name?.charAt(0) || 'U' }}
                </div>
                <div class="text-sm leading-6">
                  <p class="font-bold text-slate-900">{{ review.Name || 'Anonymous Customer' }}</p>
                  <p class="text-slate-500">{{ review.When }}</p>
                </div>
              </div>
            </div>
          </div>
          
          <div v-if="b?.reviews_link" class="mt-16 text-center">
            <a :href="b.reviews_link" target="_blank" rel="noopener noreferrer" class="text-sm font-semibold text-(--brand-ink) hover:underline">
              Read all Google reviews <UIcon name="i-lucide-external-link" class="inline-block size-3 mb-0.5 ml-1" />
            </a>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section class="py-24 sm:py-32 bg-slate-50">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16">
            <!-- Hours -->
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 mb-8">Business Hours</h2>
              <div class="space-y-4 max-w-sm">
                <div v-for="(hours, day) in b?.open_hours" :key="day" 
                     class="flex justify-between py-2 border-b border-slate-200"
                     :class="{ 'font-bold text-(--brand-ink)': day === todayDay }">
                  <span>{{ day }}</span>
                  <span class="text-slate-600">{{ hours?.[0] || 'Closed' }}</span>
                </div>
              </div>
              <div class="mt-12">
                <h3 class="text-xl font-bold text-slate-900 mb-4">Location</h3>
                <p class="text-lg text-slate-600 leading-relaxed">
                  {{ b?.address }}<br />
                  {{ b?.complete_address?.city }}, {{ b?.complete_address?.state }} {{ b?.complete_address?.postal_code }}
                </p>
                <div class="mt-6 flex flex-wrap gap-4">
                  <UButton v-if="phone" :to="`tel:${phone}`" variant="ghost" color="blue" icon="i-lucide-phone" class="text-(--brand-ink)">
                    {{ phone }}
                  </UButton>
                  <UButton v-if="b?.latitude" :to="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude || b.longtitude}`" 
                           variant="ghost" color="blue" icon="i-lucide-map" target="_blank" class="text-(--brand-ink)">
                    Get Directions
                  </UButton>
                </div>
              </div>
            </div>
            
            <!-- Map -->
            <div class="h-[400px] lg:h-auto min-h-[400px] rounded-2xl overflow-hidden shadow-lg ring-1 ring-slate-200 relative">
              <iframe v-if="b?.latitude"
                      width="100%" height="100%"
                      style="border:0"
                      loading="lazy"
                      allowfullscreen
                      referrerpolicy="no-referrer-when-downgrade"
                      :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(b.address || businessName)}`"
              ></iframe>
              <!-- Static Fallback if no Maps key (simulated since key isn't provided) -->
              <div v-else class="w-full h-full bg-slate-200 flex items-center justify-center p-8 text-center">
                <div class="flex flex-col items-center gap-4">
                  <UIcon name="i-lucide-map-pinned" class="size-12 text-slate-400" />
                  <p class="text-slate-500 font-medium">Map currently unavailable. Visit our address at {{ b?.address }}.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section v-if="allReviews.length > 0" class="py-24 sm:py-32">
        <div class="mx-auto max-w-3xl px-6 lg:px-8">
          <h2 class="text-3xl font-bold tracking-tight text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group rounded-xl border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-1.5 font-bold text-slate-900">
                Do you offer emergency roofing repairs?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition duration-300 group-open:-rotate-180" />
              </summary>
              <p class="mt-4 leading-relaxed text-slate-600">
                Yes, we are available 24 hours a day, 7 days a week to handle emergency roofing needs in Fresno and the surrounding areas.
              </p>
            </details>
            <details class="group rounded-xl border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-1.5 font-bold text-slate-900">
                Is your business wheelchair accessible?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition duration-300 group-open:-rotate-180" />
              </summary>
              <p class="mt-4 leading-relaxed text-slate-600">
                Yes, our office features a wheelchair accessible entrance and dedicated parking lot to accommodate all our clients.
              </p>
            </details>
            <details class="group rounded-xl border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-1.5 font-bold text-slate-900">
                Where are you located?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition duration-300 group-open:-rotate-180" />
              </summary>
              <p class="mt-4 leading-relaxed text-slate-600">
                We are located at 3075 W Ashlan Ave, Fresno, CA 93722. We serve the entire Central Valley region.
              </p>
            </details>
            <details v-if="b?.review_rating" class="group rounded-xl border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-1.5 font-bold text-slate-900">
                What do customers say about your service?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition duration-300 group-open:-rotate-180" />
              </summary>
              <p class="mt-4 leading-relaxed text-slate-600">
                We have a {{ b.review_rating }} rating with over {{ b.review_count }} reviews. Many customers highlight our prompt response and professional crews.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 sm:py-32 bg-slate-50 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">Get in Touch</h2>
              <p class="mt-4 text-lg text-slate-600 leading-relaxed">
                Need a roof repair or estimate? Send us a message and our team will get back to you promptly. For immediate assistance, please call us.
              </p>
              
              <div class="mt-12 space-y-6">
                <div v-if="phone" class="flex items-center gap-x-4">
                  <div class="size-10 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-sm font-semibold text-slate-500 uppercase tracking-wider">Phone</p>
                    <a :href="`tel:${phone}`" class="text-lg font-bold text-slate-900 hover:text-(--brand)">{{ phone }}</a>
                  </div>
                </div>
                <div class="flex items-center gap-x-4">
                  <div class="size-10 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-mail" class="size-5" />
                  </div>
                  <div>
                    <p class="text-sm font-semibold text-slate-500 uppercase tracking-wider">Email</p>
                    <p class="text-lg font-bold text-slate-900">{{ email }}</p>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="bg-white rounded-2xl p-8 shadow-xl ring-1 ring-slate-200">
              <form v-if="formStatus !== 'success'" @submit.prevent="handleSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="formData.website" type="text" tabindex="-1" autocomplete="off" />
                </div>
                
                <div class="grid grid-cols-1 gap-6 sm:grid-cols-2">
                  <div>
                    <label for="name" class="block text-sm font-bold leading-6 text-slate-900">Name</label>
                    <input type="text" id="name" required maxlength="100" v-model="formData.name"
                           class="mt-2 block w-full rounded-md border-0 px-3.5 py-2 text-slate-900 shadow-sm ring-1 ring-inset ring-slate-300 placeholder:text-slate-400 focus:ring-2 focus:ring-inset focus:ring-(--brand) sm:text-sm sm:leading-6 outline-hidden" />
                  </div>
                  <div>
                    <label for="email" class="block text-sm font-bold leading-6 text-slate-900">Email</label>
                    <input type="email" id="email" required maxlength="254" v-model="formData.email"
                           class="mt-2 block w-full rounded-md border-0 px-3.5 py-2 text-slate-900 shadow-sm ring-1 ring-inset ring-slate-300 placeholder:text-slate-400 focus:ring-2 focus:ring-inset focus:ring-(--brand) sm:text-sm sm:leading-6 outline-hidden" />
                  </div>
                </div>
                <div>
                  <label for="phone" class="block text-sm font-bold leading-6 text-slate-900">Phone (Optional)</label>
                  <input type="tel" id="phone" maxlength="30" v-model="formData.phone"
                         class="mt-2 block w-full rounded-md border-0 px-3.5 py-2 text-slate-900 shadow-sm ring-1 ring-inset ring-slate-300 placeholder:text-slate-400 focus:ring-2 focus:ring-inset focus:ring-(--brand) sm:text-sm sm:leading-6 outline-hidden" />
                </div>
                <div>
                  <label for="message" class="block text-sm font-bold leading-6 text-slate-900">Message</label>
                  <textarea id="message" rows="4" required maxlength="2000" v-model="formData.message"
                            class="mt-2 block w-full rounded-md border-0 px-3.5 py-2 text-slate-900 shadow-sm ring-1 ring-inset ring-slate-300 placeholder:text-slate-400 focus:ring-2 focus:ring-inset focus:ring-(--brand) sm:text-sm sm:leading-6 outline-hidden"></textarea>
                </div>
                <div>
                  <button type="submit" :disabled="formStatus === 'sending'"
                          class="w-full rounded-md bg-(--brand) px-3.5 py-2.5 text-center text-sm font-bold text-white shadow-sm hover:bg-(--brand-dark) focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand) disabled:opacity-50 transition duration-200">
                    {{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Message' }}
                  </button>
                  <p class="mt-4 text-xs text-slate-400 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
              
              <div v-else class="py-12 text-center" aria-live="polite">
                <div class="size-16 rounded-full bg-green-50 text-green-600 mx-auto flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-check-circle" class="size-10" />
                </div>
                <h3 class="text-2xl font-bold text-slate-900">Message Ready!</h3>
                <p class="mt-4 text-slate-600">
                  Your email application should have opened. If it did not, please contact us directly at <br />
                  <span class="font-bold text-(--brand-ink)">{{ email }}</span>
                </p>
                <UButton variant="ghost" class="mt-8 text-slate-500" @click="formStatus = 'idle'">Send another message</UButton>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-100 py-16">
      <div class="mx-auto max-w-7xl px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12">
          <div class="col-span-1 md:col-span-2">
            <a href="#" class="text-xl font-bold text-slate-900 flex items-center gap-2">
              <UIcon name="i-lucide-house" class="size-6 text-(--brand)" />
              {{ businessName }}
            </a>
            <p class="mt-4 text-slate-500 leading-relaxed max-w-md">
              Reliable roofing experts serving Fresno and the surrounding Central Valley communities since our founding. Quality, integrity, and durable craftsmanship in every shingle.
            </p>
          </div>
          <div>
            <h4 class="text-sm font-bold text-slate-900 uppercase tracking-widest mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="text-sm text-slate-500 hover:text-(--brand)">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="text-sm font-bold text-slate-900 uppercase tracking-widest mb-6">Contact</h4>
            <ul class="space-y-4 text-sm text-slate-500">
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 mt-0.5" />
                <span>{{ b?.address }}</span>
              </li>
              <li v-if="phone" class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
                <span>{{ phone }}</span>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-mail" class="size-4 shrink-0" />
                <span>{{ email }}</span>
              </li>
            </ul>
          </div>
        </div>
        <div class="mt-16 pt-8 border-t border-slate-50 flex flex-col sm:flex-row justify-between items-center gap-4 text-xs text-slate-400">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener" class="hover:text-slate-600">Google Maps</a>
            <a v-if="b?.order_online?.[0]?.link" :href="b.order_online[0].link" target="_blank" rel="noopener" class="hover:text-slate-600">Official Website</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-100 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex gap-3 shadow-[0_-4px_10px_rgba(0,0,0,0.05)]">
      <UButton v-if="phone" :to="`tel:${phone}`" block color="blue" size="lg" class="bg-(--brand) flex-1 h-12 text-sm font-bold">
        <UIcon name="i-lucide-phone" class="mr-2 size-4" /> Call
      </UButton>
      <UButton v-if="b?.latitude" :to="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude || b.longtitude}`" 
               block variant="outline" color="blue" size="lg" class="flex-1 h-12 text-sm font-bold border-slate-200">
        <UIcon name="i-lucide-map" class="mr-2 size-4" /> Directions
      </UButton>
    </div>
    
  </div>
</template>

<style>
/* Custom scroll padding for anchors */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Base typography refinements */
body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Custom shadow for premium feel */
.shadow-premium {
  box-shadow: 0 10px 30px -10px rgba(37, 99, 235, 0.1);
}
</style>
