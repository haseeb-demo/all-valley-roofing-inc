<script setup lang="ts">
/**
 * All Valley Roofing Inc. - Professional Landing Page
 * Built with Nuxt 4, Vue 3, Tailwind CSS v4, and Nuxt UI.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Business data computed with defensive normalization
const b = computed(() => {
  const data = live.value || {}
  return {
    ...data,
    title: cleanString(data.title) || 'All Valley Roofing Inc.',
    category: cleanString(data.category) || 'Roofing Contractor',
    description: cleanString(data.description),
    phone: cleanString(data.phone),
    web_site: cleanString(data.web_site),
    email: safeArray(data.emails)[0] || '',
    address: cleanString(data.address),
    city: cleanString(data.complete_address?.city) || 'Fresno',
    state: cleanString(data.complete_address?.state) || 'California',
    rating: safeNumber(data.review_rating),
    reviewCount: safeNumber(data.review_count),
    reviews: deduplicateReviews(safeArray(data.user_reviews)),
    images: safeArray(data.images).filter(img => typeof img === 'string' && img.startsWith('http')),
    thumbnail: cleanString(data.thumbnail),
    order_online: safeArray(data.order_online),
    about: safeArray(data.about),
    openHours: data.open_hours || {},
    lat: safeNumber(data.latitude),
    lng: safeNumber(data.longtitude || data.longitude)
  }
})

// --- SEO & Meta ---

const pageTitle = computed(() => `${b.value.title} | ${b.value.category} in ${b.value.city}`)
const pageDesc = computed(() => {
  if (b.value.description) return b.value.description.slice(0, 160)
  return `Professional roofing services in ${b.value.city}, ${b.value.state}. Open 24/7 for emergency repairs, leak inspections, and quality roof maintenance.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDesc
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

// --- Structured Data ---

useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.address,
      addressLocality: b.value.city,
      addressRegion: b.value.state,
      postalCode: b.value.complete_address?.postal_code,
      addressCountry: 'US'
    },
    telephone: b.value.phone,
    image: b.value.thumbnail,
    geo: b.value.lat && b.value.lng ? {
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    aggregateRating: b.value.rating ? {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined,
    openingHoursSpecification: formatSchemaHours(b.value.openHours)
  })
])

// --- State & Logic ---

const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  // Close menu on escape
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// --- Helpers ---

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (!s || s.toLowerCase() === 'n/a') ? '' : s
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

function deduplicateReviews(reviews: any[]) {
  const seen = new Set()
  return reviews.filter(r => {
    const id = r.review_id || r.Name + r.When
    if (seen.has(id)) return false
    seen.add(id)
    return !!(r.Description || r.text_original)
  }).slice(0, 6)
}

function formatSchemaHours(hours: Record<string, string[]>) {
  return Object.entries(hours).map(([day, ranges]) => ({
    dayOfWeek: day,
    opens: ranges.includes('Open 24 hours') ? '00:00' : (ranges[0]?.split('-')[0]?.trim() || ''),
    closes: ranges.includes('Open 24 hours') ? '23:59' : (ranges[0]?.split('-')[1]?.trim() || '')
  })).filter(h => h.opens)
}

const primaryAction = computed(() => {
  if (b.value.order_online?.[0]?.link) return { label: 'Request a Quote', link: b.value.order_online[0].link }
  if (b.value.phone) return { label: 'Call (559) 347-8232', link: `tel:${b.value.phone.replace(/\D/g, '')}` }
  return { label: 'Contact Us', link: '#contact' }
})

const heroImage = "https://images.unsplash.com/photo-1635424710928-0544e8512eca?auto=format&fit=crop&q=80&w=1920"

const enabledAttributes = computed(() => {
  return b.value.about.flatMap(group => group.options)
    .filter(opt => opt.enabled)
    .map(opt => opt.name)
})

// --- Form Logic ---

async function handleContactSubmit() {
  formError.value = ''
  
  // Honeypot check
  if (contactForm.website) {
    formStatus.value = 'success'
    return
  }

  // Basic validation
  if (!contactForm.name.trim() || !contactForm.email.trim() || !contactForm.message.trim()) {
    formError.value = 'Please fill in all required fields.'
    return
  }

  if (!/^\S+@\S+\.\S+$/.test(contactForm.email)) {
    formError.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'

  // Construct mailto
  const recipient = b.value.email || 'allvalleyroofinginc@gmail.com'
  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.name}\n` +
    `Email: ${contactForm.email}\n` +
    `Phone: ${contactForm.phone || 'Not provided'}\n\n` +
    `Message:\n${contactForm.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch (err) {
    formStatus.value = 'error'
    formError.value = 'Could not open your email application. Please contact us directly at ' + recipient
  }
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100"
    style="--brand: #1e40af; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-100 bg-white px-4 py-2 border border-(--brand) rounded-md text-(--brand-ink)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur shadow-xs border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-18 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="bg-(--brand) p-1.5 rounded-lg">
            <UIcon name="i-lucide-home" class="size-6 text-white" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-900">{{ b.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton :to="primaryAction.link" color="blue" size="md" class="bg-(--brand) hover:bg-(--brand-dark)">
            {{ primaryAction.label }}
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          class="md:hidden p-2 rounded-md text-slate-600 hover:bg-slate-50 outline-hidden"
          @click="isMenuOpen = !isMenuOpen"
          aria-label="Toggle menu"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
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
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 px-4 py-6 space-y-4 shadow-xl">
          <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" 
            :key="link" 
            :href="'#' + link.toLowerCase()" 
            class="block text-lg font-medium text-slate-900"
            @click="isMenuOpen = false"
          >
            {{ link }}
          </a>
          <UButton block :to="primaryAction.link" color="blue" size="lg" class="bg-(--brand) hover:bg-(--brand-dark)">
            {{ primaryAction.label }}
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero -->
      <section class="relative min-h-[85vh] flex items-center py-20 overflow-hidden bg-slate-900">
        <div class="absolute inset-0 z-0">
          <img 
            :src="heroImage" 
            alt="Roof repair and construction"
            class="w-full h-full object-cover opacity-40"
            fetchpriority="high"
            decoding="async"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-t from-slate-900 via-slate-900/40 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <UBadge color="blue" variant="soft" class="mb-6 rounded-full px-4 py-1 text-sm font-semibold tracking-wide uppercase">
              24/7 Roofing Specialists
            </UBadge>
            <h1 class="text-4xl sm:text-6xl font-extrabold text-white leading-tight text-pretty mb-6">
              Expert Roofing Solutions for the <span class="text-blue-400">All Valley</span> Region
            </h1>
            <p class="text-lg sm:text-xl text-slate-300 leading-relaxed mb-10 text-pretty">
              Providing reliable, around-the-clock roofing repairs, leak inspections, and professional contracting in {{ b.city }}, {{ b.state }}. We protect your home when you need it most.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton :to="primaryAction.link" size="xl" color="blue" class="bg-(--brand) hover:bg-(--brand-dark) px-8 py-4 text-lg">
                {{ primaryAction.label }}
              </UButton>
              <UButton to="#about" size="xl" variant="outline" class="text-white border-white/30 hover:bg-white/10 px-8 py-4 text-lg">
                Learn More
              </UButton>
            </div>
            
            <div v-if="b.rating" class="mt-12 flex items-center gap-6">
              <div class="flex items-center gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                  class="size-5" 
                  :class="i <= Math.round(b.rating) ? 'text-amber-400 fill-amber-400' : 'text-slate-600'" />
              </div>
              <span class="text-slate-300 font-medium">{{ b.rating }} / 5 rating from {{ b.reviewCount }} customers</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="relative z-20 -mt-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-px bg-slate-200 rounded-2xl overflow-hidden shadow-2xl">
          <div class="bg-white p-6 flex flex-col items-center text-center">
            <UIcon name="i-lucide-clock" class="size-8 text-(--brand-ink) mb-3" />
            <span class="text-xs uppercase font-bold tracking-widest text-slate-400 mb-1">Availability</span>
            <span class="text-sm font-semibold text-slate-900">Open 24 Hours / 7 Days</span>
          </div>
          <div class="bg-white p-6 flex flex-col items-center text-center">
            <UIcon name="i-lucide-map-pin" class="size-8 text-(--brand-ink) mb-3" />
            <span class="text-xs uppercase font-bold tracking-widest text-slate-400 mb-1">Service Area</span>
            <span class="text-sm font-semibold text-slate-900">{{ b.city }}, {{ b.state }}</span>
          </div>
          <div class="bg-white p-6 flex flex-col items-center text-center">
            <UIcon name="i-lucide-shield-check" class="size-8 text-(--brand-ink) mb-3" />
            <span class="text-xs uppercase font-bold tracking-widest text-slate-400 mb-1">Category</span>
            <span class="text-sm font-semibold text-slate-900">{{ b.category }}</span>
          </div>
          <div class="bg-white p-6 flex flex-col items-center text-center">
            <UIcon name="i-lucide-users" class="size-8 text-(--brand-ink) mb-3" />
            <span class="text-xs uppercase font-bold tracking-widest text-slate-400 mb-1">Expertise</span>
            <span class="text-sm font-semibold text-slate-900">Professional Contractors</span>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="scroll-mt-24 py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16 items-center">
            <div>
              <h2 class="text-base font-bold tracking-wider text-(--brand-ink) uppercase mb-3">About the Company</h2>
              <h3 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-6 leading-tight">
                Your Trusted Partner for Roof Protection in the Valley
              </h3>
              <div class="space-y-4 text-slate-600 leading-relaxed text-pretty">
                <p v-if="b.description">{{ b.description }}</p>
                <p v-else>
                  {{ b.title }} is a dedicated roofing contractor serving the {{ b.city }} community and surrounding areas. We understand that a roof is more than just shingles and tiles—it's the primary defense for your home and family. 
                </p>
                <p>
                  With our round-the-clock availability, we specialize in responding promptly to roofing emergencies, leaks, and structural concerns. Our team is committed to providing efficient, professional service that addresses your roofing needs with precision.
                </p>
              </div>

              <div class="mt-10 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div v-for="attr in enabledAttributes" :key="attr" class="flex items-center gap-3">
                  <div class="size-6 bg-blue-100 rounded-full flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4 text-(--brand-ink)" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">{{ attr }}</span>
                </div>
              </div>
            </div>
            <div class="mt-12 lg:mt-0">
              <div class="relative">
                <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-2xl">
                  <img 
                    src="https://images.unsplash.com/photo-1517048676732-d65bc937f952?auto=format&fit=crop&q=80&w=1200" 
                    alt="Roofing consultation"
                    class="w-full h-full object-cover"
                    loading="lazy"
                  />
                </div>
                <div class="absolute -bottom-6 -left-6 bg-(--brand) text-white p-8 rounded-2xl shadow-xl hidden sm:block">
                  <p class="text-4xl font-bold mb-1">24/7</p>
                  <p class="text-sm font-medium opacity-90 uppercase tracking-wide">Emergency Support</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="scroll-mt-24 py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-base font-bold tracking-wider text-(--brand-ink) uppercase mb-3">Our Services</h2>
            <h3 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-6">Complete Roofing Care</h3>
            <p class="text-slate-600 leading-relaxed">
              Based on our professional category as a roofing contractor, we offer a comprehensive suite of services to ensure your property remains dry and secure.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-12 bg-blue-50 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-droplets" class="size-6 text-(--brand-ink) group-hover:text-white" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-4">Emergency Leak Repair</h4>
              <p class="text-slate-600 text-sm leading-relaxed mb-6">
                Prompt response to active leaks to prevent internal water damage. We assess the source and provide immediate sealing solutions.
              </p>
              <ul class="space-y-2 text-sm text-slate-500">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4" /> Storm Damage Repair</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4" /> Flashing Repairs</li>
              </ul>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-12 bg-blue-50 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-layers" class="size-6 text-(--brand-ink) group-hover:text-white" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-4">Roof Maintenance</h4>
              <p class="text-slate-600 text-sm leading-relaxed mb-6">
                Preventative care to extend the life of your roof. We provide tile realignment, gutter cleaning assistance, and surface inspections.
              </p>
              <ul class="space-y-2 text-sm text-slate-500">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4" /> Tile Realignment</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4" /> Debris Removal</li>
              </ul>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-12 bg-blue-50 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-clipboard-check" class="size-6 text-(--brand-ink) group-hover:text-white" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-4">Professional Inspection</h4>
              <p class="text-slate-600 text-sm leading-relaxed mb-6">
                Detailed roofing assessments for homeowners and insurance claims. We provide honest estimates based on the actual condition of your roof.
              </p>
              <ul class="space-y-2 text-sm text-slate-500">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4" /> Structural Assessment</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4" /> Insurance Estimates</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery (if thumbnail exists) -->
      <section v-if="b.thumbnail" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12">
            <h2 class="text-3xl font-bold text-slate-900">Premises & Projects</h2>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div class="aspect-video rounded-xl overflow-hidden bg-slate-100 shadow-sm border border-slate-100">
              <img 
                :src="b.thumbnail" 
                alt="Business premises"
                class="w-full h-full object-cover"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="(e: any) => e.target.parentElement.remove()"
              />
            </div>
            <!-- Illustrative Stock Gallery -->
            <div class="aspect-video rounded-xl overflow-hidden bg-slate-100 shadow-sm border border-slate-100 group">
              <img 
                src="https://images.unsplash.com/photo-1628744223951-be2803298fb0?auto=format&fit=crop&q=80&w=800" 
                alt="Roof installation illustrative"
                class="w-full h-full object-cover grayscale-20 group-hover:grayscale-0 transition-all duration-500"
                loading="lazy"
              />
            </div>
            <div class="aspect-video rounded-xl overflow-hidden bg-slate-100 shadow-sm border border-slate-100 group">
              <img 
                src="https://images.unsplash.com/photo-1631675571470-4ddd6747971b?auto=format&fit=crop&q=80&w=800" 
                alt="Roof detail illustrative"
                class="w-full h-full object-cover grayscale-20 group-hover:grayscale-0 transition-all duration-500"
                loading="lazy"
              />
            </div>
          </div>
          <p class="text-center text-xs text-slate-400 mt-6 italic">Images are for illustrative purposes and depict standard roofing practices.</p>
        </div>
      </section>

      <!-- CTA Band -->
      <section class="py-20 bg-(--brand) relative overflow-hidden">
        <div class="absolute inset-0 opacity-10">
          <div class="absolute inset-0 bg-[radial-gradient(#fff_1px,transparent_1px)] [background-size:20px_20px]"></div>
        </div>
        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <h3 class="text-3xl sm:text-4xl font-bold text-white mb-6">Facing a Roof Emergency?</h3>
          <p class="text-xl text-blue-100 mb-10 max-w-2xl mx-auto">
            We are available 24/7 in Fresno and surrounding areas to help you secure your property.
          </p>
          <div class="flex flex-col sm:flex-row justify-center gap-4">
            <UButton :to="primaryAction.link" size="xl" color="white" class="text-(--brand-ink) font-bold px-10">
              {{ primaryAction.label }}
            </UButton>
            <UButton to="tel:5593478232" size="xl" variant="outline" class="text-white border-white/50 hover:bg-white/10 px-10">
              Call (559) 347-8232
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="scroll-mt-24 py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row items-end justify-between gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-base font-bold tracking-wider text-(--brand-ink) uppercase mb-3">Testimonials</h2>
              <h3 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-4">Customer Experiences</h3>
              <p class="text-slate-600">Selected reviews from customers highlighting our response times and professional service.</p>
            </div>
            <div v-if="b.rating" class="bg-slate-50 p-6 rounded-2xl flex items-center gap-6 border border-slate-100">
              <div class="text-4xl font-bold text-slate-900">{{ b.rating }}</div>
              <div class="flex flex-col">
                <div class="flex gap-0.5">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                    class="size-5" 
                    :class="i <= Math.round(b.rating) ? 'text-amber-400 fill-amber-400' : 'text-slate-200'" />
                </div>
                <span class="text-sm font-medium text-slate-500 mt-1">{{ b.reviewCount }} Total Reviews</span>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.reviews" :key="review.review_id" class="bg-white p-8 rounded-2xl border border-slate-100 shadow-sm flex flex-col">
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name || 'Verified Customer' }}</div>
                  <div class="text-xs text-slate-400">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex gap-0.5 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                  class="size-4" 
                  :class="i <= (review.Rating || 5) ? 'text-amber-400 fill-amber-400' : 'text-slate-200'" />
              </div>
              <p class="text-slate-600 text-sm leading-relaxed line-clamp-6 italic">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact & Hours -->
      <section id="contact" class="scroll-mt-24 py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-16">
            
            <!-- Left: Contact Methods & Hours -->
            <div class="lg:col-span-5">
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Get In Touch</h2>
              
              <div class="space-y-8">
                <!-- Info Cards -->
                <div class="flex gap-4">
                  <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-wider mb-1">Phone Number</p>
                    <a href="tel:5593478232" class="text-xl font-bold text-slate-900 hover:text-(--brand-ink) transition-colors">
                      (559) 347-8232
                    </a>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-wider mb-1">Location</p>
                    <p class="text-lg font-medium text-slate-900">{{ b.address }}</p>
                    <p class="text-slate-500">{{ b.city }}, {{ b.state }} {{ b.complete_address?.postal_code }}</p>
                  </div>
                </div>

                <div v-if="b.order_online?.[0]?.link" class="flex gap-4">
                  <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-external-link" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-wider mb-1">Online Booking</p>
                    <a :href="b.order_online[0].link" target="_blank" rel="noopener noreferrer" class="text-lg font-medium text-(--brand-ink) underline decoration-blue-200 hover:decoration-blue-500 transition-all">
                      Visit Website Request Page
                    </a>
                  </div>
                </div>
              </div>

              <!-- Hours -->
              <div class="mt-16 bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
                <h3 class="text-xl font-bold text-slate-900 mb-6 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink)" />
                  Operating Hours
                </h3>
                <div class="space-y-3">
                  <div v-for="(ranges, day) in b.openHours" :key="day" 
                    class="flex justify-between text-sm py-1 border-b border-slate-50 last:border-0"
                    :class="todayDay === day ? 'font-bold text-(--brand-ink)' : 'text-slate-600'">
                    <span>{{ day }}</span>
                    <span class="flex items-center gap-2">
                      <UBadge v-if="ranges.includes('Open 24 hours')" size="xs" color="blue" variant="soft">24 Hours</UBadge>
                      <span v-else>{{ ranges[0] || 'Closed' }}</span>
                      <UIcon v-if="todayDay === day" name="i-lucide-arrow-left" class="size-3" />
                    </span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right: Contact Form -->
            <div class="lg:col-span-7 bg-white p-8 sm:p-12 rounded-3xl shadow-xl border border-slate-100">
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
              <p class="text-slate-500 mb-10">Fill out the form below and we will prepare a message in your email application.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input 
                      id="name"
                      v-model="contactForm.name"
                      type="text"
                      required
                      maxlength="100"
                      placeholder="Your Name"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-blue-100 outline-hidden transition-all"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input 
                      id="email"
                      v-model="contactForm.email"
                      type="email"
                      required
                      maxlength="254"
                      placeholder="you@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-blue-100 outline-hidden transition-all"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    id="phone"
                    v-model="contactForm.phone"
                    type="tel"
                    maxlength="30"
                    placeholder="(555) 000-0000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-blue-100 outline-hidden transition-all"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message *</label>
                  <textarea 
                    id="message"
                    v-model="contactForm.message"
                    required
                    maxlength="2000"
                    rows="4"
                    placeholder="Tell us about your roofing needs..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-blue-100 outline-hidden transition-all"
                  ></textarea>
                </div>

                <div v-if="formError" class="p-4 bg-red-50 border border-red-100 rounded-xl flex items-center gap-3 text-red-700 text-sm" aria-live="polite">
                  <UIcon name="i-lucide-alert-circle" class="size-5 shrink-0" />
                  {{ formError }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 bg-green-50 border border-green-100 rounded-xl space-y-2 text-green-800 text-sm" aria-live="polite">
                  <div class="flex items-center gap-3 font-bold">
                    <UIcon name="i-lucide-check-circle" class="size-5 shrink-0" />
                    Enquiry Prepared
                  </div>
                  <p>Your email application should have opened. Please click 'Send' in your app to complete the submission.</p>
                  <p v-if="b.email" class="text-xs opacity-75">Alternatively, email us directly at: {{ b.email }}</p>
                </div>

                <div class="pt-4">
                  <button 
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg shadow-blue-900/10 transition-all active:scale-98 disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-3"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader" class="size-5 animate-spin" />
                    Open Email Application
                  </button>
                  <p class="mt-4 text-center text-xs text-slate-400">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- Map -->
      <section v-if="b.address" class="h-96 w-full bg-slate-100 grayscale hover:grayscale-0 transition-all duration-700 overflow-hidden relative">
        <iframe
          v-if="b.lat && b.lng"
          class="w-full h-full border-0"
          loading="lazy"
          allowfullscreen
          referrerpolicy="no-referrer-when-downgrade"
          :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(b.address)}&center=${b.lat},${b.lng}&zoom=15`"
        ></iframe>
        <div v-else class="flex items-center justify-center h-full bg-slate-200">
          <UButton :to="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.address)}`" target="_blank" color="blue" size="xl">
            View on Google Maps
          </UButton>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-24 pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16 pb-16 border-b border-slate-800">
          <div class="space-y-6">
            <div class="flex items-center gap-2">
              <div class="bg-(--brand) p-1.5 rounded-lg">
                <UIcon name="i-lucide-home" class="size-6 text-white" />
              </div>
              <span class="font-bold text-xl tracking-tight">{{ b.title }}</span>
            </div>
            <p class="text-slate-400 text-sm leading-relaxed text-pretty">
              Leading roofing contractor providing quality repairs, replacements, and 24/7 emergency support throughout Fresno and the All Valley area.
            </p>
          </div>

          <div>
            <h4 class="font-bold mb-6 text-lg">Quick Links</h4>
            <ul class="space-y-4 text-sm text-slate-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Our Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Get a Quote</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6 text-lg">Contact Info</h4>
            <ul class="space-y-4 text-sm text-slate-400">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-blue-400" />
                <span>{{ b.address }}<br/>{{ b.city }}, {{ b.state }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-blue-400" />
                <a href="tel:5593478232" class="hover:text-white transition-colors">{{ b.phone }}</a>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-5 shrink-0 text-blue-400" />
                <span>Available 24/7</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6 text-lg">Service Area</h4>
            <p class="text-sm text-slate-400 leading-relaxed">
              We proudly serve the entire Fresno region, including Clovis, Madera, and the surrounding Central Valley communities.
            </p>
            <div class="mt-6">
              <UButton :to="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.address)}`" target="_blank" color="blue" variant="soft" size="sm" block>
                Get Directions
              </UButton>
            </div>
          </div>
        </div>

        <div class="flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-slate-500 text-sm">
            &copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.
          </p>
          <div v-if="b.link" class="flex gap-4">
            <a :href="b.link" target="_blank" rel="noopener noreferrer" class="text-slate-500 hover:text-white transition-colors">
              <UIcon name="i-lucide-map" class="size-6" />
              <span class="sr-only">Google Maps Profile</span>
            </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-100 px-4 py-3 pb-[env(safe-area-inset-bottom,12px)] shadow-[0_-4px_20px_rgba(0,0,0,0.1)]">
      <div class="grid grid-cols-2 gap-3">
        <UButton to="tel:5593478232" size="xl" color="blue" class="bg-(--brand) flex items-center justify-center gap-2">
          <UIcon name="i-lucide-phone-call" class="size-5" />
          Call Now
        </UButton>
        <UButton :to="primaryAction.link" size="xl" variant="outline" color="blue" class="flex items-center justify-center gap-2">
          <UIcon name="i-lucide-message-square" class="size-5" />
          Enquire
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom utility for masking images if needed */
.grayscale-20 {
  filter: grayscale(0.2);
}

/* Ensure brand color integration with Nuxt UI and Tailwind */
:root {
  --brand: #1e40af;
  --brand-dark: #1e3a8a;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
}
</style>
