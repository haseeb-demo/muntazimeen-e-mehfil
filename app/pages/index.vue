<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const business = {
  title: 'Muntazimeen e mehfil',
  category: 'Event management company',
  categories: ['Event management company', 'Marketing agency'],
  address: 'Main G 12 Road, near Mehran Block Factory, opposite Street 787, Dhok Abdullah G-13, Islamabad, 44000, Pakistan',
  complete_address: {
    borough: 'Dhok Abdullah G-13',
    street: 'Main G 12 Road, near Mehran Block Factory, opposite Street 787',
    city: 'Islamabad',
    postal_code: '44000',
    state: '',
    country: 'PK'
  },
  phone: '+92 347 0004272',
  web_site: '',
  latitude: 33.6600854,
  longitude: 72.9829919,
  timezone: 'Asia/Karachi',
  review_count: 27,
  review_rating: 5,
  reviews_per_rating: { '1': 0, '2': 0, '3': 0, '4': 1, '5': 26 },
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLf_lLOGlNc1YwKSq173AYdEtDfjmLbpKQM7toXgCAfc9MDcTcomLCUH2g2aaB3DVrj4WECU-wWgwhmR03VEUjg1dspd8L_onGZz8ZZq6yjl5v_lwif08JZSateCodQHzsXG4fjZ=w1200-k-no',
  open_hours: {
    Monday: ['9 AM–5:30 PM'],
    Tuesday: ['9 AM–5:30 PM'],
    Wednesday: ['9 AM–5:30 PM'],
    Thursday: ['9 AM–5:30 PM'],
    Friday: ['9 AM–1 PM', '2:30–7:30 PM'],
    Saturday: ['10 AM–8 PM'],
    Sunday: ['Closed']
  },
  about: [
    {
      id: 'accessibility',
      name: 'Accessibility',
      options: [{ name: 'Wheelchair accessible seating', enabled: true }]
    }
  ],
  user_reviews: [
    {
      Name: 'S A',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocI43sxOaJMpb7JxWp06EM73cFDrltQgL2PAfi5uGyMXmKiOaA=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Thankyou so much Team Muntazimeen e mehfil for making my event memorable. I loved each and every detailing of my event. Will surely reach out for the upcoming events in my family. Couldn’t ask for better management services.',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLcwmoP-XUT3J3Ugd0pWIaGnH_tdQetaDRhlyfCoNON7t9nonJGWV8rh9qkwUu_uen9rcyL1NfPs30f5W1L4CfaUsGgkk2CFsrDILj1cRevPtEvI__HsxMOMb4hZs0J-IqLgSRJO=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLesO02MkCry5AeieHgHUNBYHCI15CvV_zAbjCSHWsTNzgiL8l_z2Rvfy7FmgGivb-kLWHJhds-WNsYOngYuTo3_8mgcazFNEk7GDfSOgntWU8A9-urBXVb-p8R3kSERV3X2DSarCg=k-no'
      ],
      published_at: '2024-04-25T19:55:31.221872Z',
      language: 'en'
    },
    {
      Name: 'nashrah masood',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUwDQDFKEJcQ31YA5umgzoI_DAeet99m7i3JN_qonRNDigGrS38=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Choosing Muntazimeen-e-mehfil for my events has been an absolute game-changer. Their dedication to crafting unforgettable experiences is truly commendable. What sets them apart is their ability to infuse each event with a unique charm, thanks to their top-notch decor services. Whether it\'s a wedding or a corporate affair, Muntazimeen-e-mehfil ensures every detail is a reflection of my vision, making the event truly special. Their personal touch and commitment to excellence make them my go-to event management company for creating moments that last a lifetime.',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLc7GvLhkdzurb9o7bn3TSA4MZt6bVdUtDpJCfkafyJ5eSjWvmYZ3N3Q-nnyGFgUmzmhAw_XZyNJp4iA0jpu70iWP6zHX2_CnDh-t2Tcf2oJQc-dDrHK5qfVwWxUVlobe0uDfkjE=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLftR9d6N-74PSU1ELOictP5oVhmTG1Pd94a3sH56JqC2j74JkRI6wlTQ5OAdlxNA_exuAjWPhumbAcjlIpmNkAjYy8q3fQC3W0JaJ0wBpYTKcK0t-oM9KD8ZYQ6H2RLD53Kt-cSWQ=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLfyDQeFe60cSrQTjCZPAdueG0x9ariBLkMom6BBnz_mOr5tJZDluuK-YBgp2ebn2MDMArTNU7x9Sx-F7VfDVOUD_Fv4qfn_JAB6Q0sx7wXcOzAKO8oHcVwINje851HpSSNiyb8=k-no'
      ],
      published_at: '2024-02-14T17:10:34.655469Z',
      language: 'en'
    },
    {
      Name: 'Aqsa Khaliq',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUaMoAaBi8sRgkVUN1iqn7T99ESPFONMWO-HtLXzulfuwSAoHLl=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'It’s a great company. The management is quite accommodating, the prices are very reasonable and the staff (especially Adnan) take the work very seriously. I would use them again and suggest them for your events.',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLdJJ-FlS7JCz03WBAhVRGDd_jxLOQkENkbQQumfs9HNPGRTUAn5OvA6dLXAxmxIWY0iFMRxFQI4d_6KV5vt6bRNNgqKF1bcx6Of1-5uFrzpq6HHGeHaYGGNl0U1szqJuFcj6vun=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLeIfJBKq0lNjfMGpYo7ThKSyZF7MAyW-yp90-Ed9qSaSw8z-5QaVyE5LOIfB2onxHWPGNBYnssety2MfOitgyf51YKb4cuBTZbs5mM_NFDeMy-ap-Nv5k5OOmMbXzFz7ejCh90neA=k-no'
      ],
      published_at: '2025-03-15T19:52:26.694411Z',
      language: 'en'
    },
    {
      Name: 'Rabbea Tanveer Alam',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocIfHPv9Hx6EdifSkJUPIO32GvYIczbUQviJKSvlcuS4l1zK-w=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Hired Muntazimeen e Mehfil for my brother’s wedding, and they did an incredible job! The decor was beautiful, turning our home into a stunning setup, and every detail was perfect. The food was delicious, especially the naans – soft, fresh, and a huge hit with everyone. Highly recommend them for their professionalism and amazing service!',
      Images: null,
      published_at: '2024-11-01T15:29:53.247414Z',
      language: 'en'
    },
    {
      Name: 'Muhammad Awais Saleem',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjWM4twPtvWfB1A9MMcJWbroUSKBOqsHZQXd4sw1_wj_awcs0s8e=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Efficiency and quality coexist seamlessly here. Their punctuality is remarkable, and the standard of work is consistently high, never compromised. Truly exceptional.\nHighly recommend',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLddszsSiqNE5BlWukNV5J4wVlQRoYISBZMYlO3UZ7b9hWL1PLYST5reUBZ_h__d8wT_3oeCE_Ms-aVDkVNrTzylZOFNBb3K_8vl6lS-ud2gQqcFCuhzqEcMiRcWLm07tZO4fTVwug=k-no'
      ],
      published_at: '2024-05-13T13:50:51.715805Z',
      language: 'en'
    }
  ]
}

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

const seoTitle = `${business.title} | ${business.category} in ${business.complete_address.city}`
const seoDescription = `Discover ${business.title}, a premier ${business.category.toLowerCase()} located in ${business.complete_address.borough}, ${business.complete_address.city}. Rated 5.0 on Google with 27 reviews. Specializing in weddings, corporate events, and bespoke decor.`

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    image: business.thumbnail,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

const brandColors = {
  '--brand': '#0d9488',
  '--brand-dark': '#0f766e',
  '--brand-soft': '#f0fdfa',
  '--brand-ink': '#134e4a'
}

const mobileMenuOpen = ref(false)
const todayWeekday = ref<string | null>(null)

onMounted(() => {
  try {
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone })
    todayWeekday.value = formatter.format(new Date())
  } catch {
    todayWeekday.value = null
  }
})

const cleanPhoneHref = computed(() => `tel:${business.phone.replace(/[^\+\d]/g, '')}`)
const directionsUrl = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`)
const mapEmbedUrl = computed(() => `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`)

const reviewPhotos = computed(() => {
  const photos: { url: string; name: string }[] = []
  for (const r of business.user_reviews) {
    if (r.Images) {
      for (const img of r.Images) {
        photos.push({ url: img, name: r.Name })
      }
    }
  }
  return photos.slice(0, 9)
})

const expandedReviews = ref<Record<number, boolean>>({})
const toggleReview = (idx: number) => {
  expandedReviews.value[idx] = !expandedReviews.value[idx]
}

const formatDate = (iso: string) => {
  try {
    const d = new Date(iso)
    return d.toLocaleDateString('en-US', { month: 'long', year: 'numeric' })
  } catch {
    return ''
  }
}
</script>

<template>
  <div :style="brandColors" class="min-h-screen bg-white text-stone-900 font-sans selection:bg-(--brand) selection:text-white antialiased">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand)">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-xl sm:text-2xl font-bold tracking-tight text-stone-900">
          {{ business.title }}
        </a>

        <nav class="hidden md:flex items-center space-x-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#gallery" v-if="reviewPhotos.length > 0" class="hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center space-x-4">
          <a
            :href="cleanPhoneHref"
            class="inline-flex items-center justify-center px-5 py-2.5 rounded-full text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>

        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus-visible:ring-2 focus-visible:ring-(--brand)"
          @click="mobileMenuOpen = !mobileMenuOpen"
          :aria-expanded="mobileMenuOpen"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" class="md:hidden bg-white border-b border-stone-200 px-4 pt-2 pb-6 space-y-3">
        <a
          href="#about"
          class="block py-2 text-stone-700 font-medium hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >About</a>
        <a
          href="#services"
          class="block py-2 text-stone-700 font-medium hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >Services</a>
        <a
          href="#gallery"
          v-if="reviewPhotos.length > 0"
          class="block py-2 text-stone-700 font-medium hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >Gallery</a>
        <a
          href="#reviews"
          class="block py-2 text-stone-700 font-medium hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >Reviews</a>
        <a
          href="#hours"
          class="block py-2 text-stone-700 font-medium hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >Hours</a>
        <a
          href="#contact"
          class="block py-2 text-stone-700 font-medium hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >Contact</a>
        <div class="pt-2">
          <a
            :href="cleanPhoneHref"
            class="flex items-center justify-center w-full py-3 rounded-full text-white bg-(--brand) font-semibold shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative overflow-hidden py-20 lg:py-32 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center space-x-2 px-3 py-1 rounded-full bg-white text-(--brand-ink) text-xs font-semibold shadow-xs">
                <UIcon name="i-lucide-star" class="w-3.5 h-3.5 text-amber-500 fill-amber-500" />
                <span>{{ business.review_rating }}.0 rating on Google &middot; {{ business.review_count }} verified reviews</span>
              </div>
              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 text-balance">
                Exceptional events &amp; bespoke decor in {{ business.complete_address.borough }}
              </h1>
              <p class="text-lg text-stone-600 text-pretty max-w-2xl">
                Expert event management and marketing agency services tailored to turn your weddings, corporate affairs, and special occasions into unforgettable experiences.
              </p>
              <div class="flex flex-wrap gap-4 pt-2">
                <a
                  :href="cleanPhoneHref"
                  class="inline-flex items-center justify-center px-7 py-3.5 rounded-full text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-md hover:shadow-lg"
                >
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                  Call {{ business.phone }}
                </a>
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-7 py-3.5 rounded-full text-base font-semibold text-stone-800 bg-white hover:bg-stone-50 border border-stone-300 transition-all shadow-xs"
                >
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-stone-500" />
                  Get Directions
                </a>
              </div>
            </div>
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-2xl bg-white border border-stone-200 aspect-4/3">
                <img
                  :src="business.thumbnail"
                  :alt="`${business.title} – ${business.category}`"
                  width="800"
                  height="600"
                  fetchpriority="high"
                  loading="eager"
                  decoding="async"
                  class="w-full h-full object-cover"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-y border-stone-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x divide-stone-100 first:divide-none">
            <div class="px-2">
              <p class="text-xs uppercase tracking-wider text-stone-500 font-medium">Rating</p>
              <p class="mt-1 text-xl font-bold text-stone-900 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-star" class="w-5 h-5 text-amber-500 fill-amber-500" />
                5.0 / 5.0
              </p>
            </div>
            <div class="px-2">
              <p class="text-xs uppercase tracking-wider text-stone-500 font-medium">Location</p>
              <p class="mt-1 text-base font-semibold text-stone-900">{{ business.complete_address.borough }}, {{ business.complete_address.city }}</p>
            </div>
            <div class="px-2">
              <p class="text-xs uppercase tracking-wider text-stone-500 font-medium">Specialty</p>
              <p class="mt-1 text-base font-semibold text-stone-900">Event &amp; Decor Management</p>
            </div>
            <div class="px-2">
              <p class="text-xs uppercase tracking-wider text-stone-500 font-medium">Accessibility</p>
              <p class="mt-1 text-base font-semibold text-stone-900">Wheelchair Accessible Seating</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-24 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">About the Company</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Crafting unforgettable moments with precision and personal touch
            </h3>
            <p class="text-lg text-stone-600 leading-relaxed text-pretty pt-2">
              Located in {{ business.complete_address.borough }}, {{ business.complete_address.city }}, <span class="font-semibold text-stone-800">{{ business.title }}</span> operates as a trusted event management company and marketing agency. Reviewers consistently highlight meticulous decor services, prompt punctuality, and accommodating management that turns weddings, family celebrations, and corporate affairs into lasting memories.
            </p>
          </div>
        </div>
      </section>

      <!-- Services & Offerings -->
      <section id="services" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">Our Expertise</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Comprehensive Event Management Services</h3>
            <p class="text-stone-600">Built on verified client experiences and professional standards across Islamabad.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-calendar-days" class="w-6 h-6" />
                </div>
                <h4 class="text-xl font-bold text-stone-900">Event Planning &amp; Management</h4>
                <p class="text-stone-600 text-sm leading-relaxed">
                  End-to-end coordination for weddings, family gatherings, and corporate functions with reliable scheduling and seamless execution.
                </p>
              </div>
            </div>

            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-sparkles" class="w-6 h-6" />
                </div>
                <h4 class="text-xl font-bold text-stone-900">Bespoke Decor Services</h4>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Stunning transformations for homes and venues, infusing unique charm and meticulous attention to detail into every corner.
                </p>
              </div>
            </div>

            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-megaphone" class="w-6 h-6" />
                </div>
                <h4 class="text-xl font-bold text-stone-900">Marketing Agency Support</h4>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Strategic promotional support and professional coordination to ensure your corporate or private launch makes an impact.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section id="gallery" v-if="reviewPhotos.length > 0" class="py-24 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">Visual Portfolio</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Photos shared by guests on Google</h3>
            <p class="text-stone-600">Glimpses of real events and setups managed by our team.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(photo, idx) in reviewPhotos"
              :key="idx"
              class="relative rounded-xl overflow-hidden shadow-sm bg-white aspect-4/3 border border-stone-200 group"
            >
              <img
                :src="photo.url"
                :alt="`Event photo shared by ${photo.name} in a Google review`"
                width="600"
                height="450"
                loading="lazy"
                decoding="async"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">Client Feedback Highlights</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Why families and brands choose us</h3>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200 space-y-4">
              <div class="flex items-center space-x-1 text-amber-500">
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
              </div>
              <p class="text-stone-700 italic text-sm leading-relaxed">
                &ldquo;Their dedication to crafting unforgettable experiences is truly commendable. What sets them apart is their ability to infuse each event with a unique charm.&rdquo;
              </p>
              <p class="text-xs font-semibold text-stone-900">&mdash; Nashrah Masood, Google Review</p>
            </div>

            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200 space-y-4">
              <div class="flex items-center space-x-1 text-amber-500">
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
              </div>
              <p class="text-stone-700 italic text-sm leading-relaxed">
                &ldquo;The management is quite accommodating, the prices are very reasonable and the staff take the work very seriously.&rdquo;
              </p>
              <p class="text-xs font-semibold text-stone-900">&mdash; Aqsa Khaliq, Google Review</p>
            </div>

            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200 space-y-4">
              <div class="flex items-center space-x-1 text-amber-500">
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
              </div>
              <p class="text-stone-700 italic text-sm leading-relaxed">
                &ldquo;Efficiency and quality coexist seamlessly here. Their punctuality is remarkable, and the standard of work is consistently high.&rdquo;
              </p>
              <p class="text-xs font-semibold text-stone-900">&mdash; Muhammad Awais Saleem, Google Review</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            <div class="lg:col-span-5 space-y-6">
              <h2 class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">Verified Client Reviews</h2>
              <h3 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">What our clients say on Google</h3>
              <div class="flex items-baseline space-x-3">
                <span class="text-5xl font-bold text-stone-900">5.0</span>
                <div>
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
                  </div>
                  <p class="text-sm text-stone-500 mt-1">Based on {{ business.review_count }} reviews</p>
                </div>
              </div>

              <div class="space-y-2 pt-4">
                <div v-for="(count, stars) in business.reviews_per_rating" :key="stars" class="flex items-center space-x-3 text-sm">
                  <span class="w-12 text-stone-600 font-medium">{{ stars }} stars</span>
                  <div class="flex-1 h-3 bg-stone-200 rounded-full overflow-hidden">
                    <div
                      class="h-full bg-amber-500 rounded-full"
                      :style="{ width: `${(count / business.review_count) * 100}%` }"
                    ></div>
                  </div>
                  <span class="w-8 text-right text-stone-500 font-medium">{{ count }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 space-y-6">
              <div
                v-for="(review, index) in business.user_reviews"
                :key="index"
                class="p-6 rounded-2xl bg-white border border-stone-200 shadow-xs space-y-4"
              >
                <div class="flex items-center justify-between">
                  <div class="flex items-center space-x-3">
                    <img
                      :src="review.ProfilePicture"
                      :alt="review.Name"
                      width="40"
                      height="40"
                      loading="lazy"
                      class="w-10 h-10 rounded-full object-cover"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <div>
                      <h4 class="font-semibold text-stone-900 text-sm">{{ review.Name }}</h4>
                      <p class="text-xs text-stone-500">{{ formatDate(review.published_at) }}</p>
                    </div>
                  </div>
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
                  </div>
                </div>

                <p
                  class="text-stone-700 text-sm leading-relaxed whitespace-pre-line"
                  :class="{ 'line-clamp-3': !expandedReviews[index] }"
                >
                  {{ review.Description }}
                </p>

                <button
                  v-if="review.Description.length > 200"
                  type="button"
                  class="text-xs font-semibold text-(--brand) hover:underline"
                  @click="toggleReview(index)"
                >
                  {{ expandedReviews[index] ? 'Show less' : 'Read more' }}
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-24 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">Schedule</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Opening Hours</h3>
            <p class="text-stone-600">Plan your visit or consultation according to our weekly schedule.</p>
          </div>

          <div class="bg-stone-50 rounded-2xl border border-stone-200 overflow-hidden shadow-xs">
            <div
              v-for="(times, day) in business.open_hours"
              :key="day"
              class="flex items-center justify-between px-6 py-4 border-b border-stone-200 last:border-none"
              :class="{ 'bg-(--brand-soft) font-semibold': todayWeekday === day }"
            >
              <span class="text-stone-800 flex items-center space-x-2">
                <span>{{ day }}</span>
                <span v-if="todayWeekday === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-normal">Today</span>
              </span>
              <div class="text-right">
                <span v-if="times.length === 1" class="text-sm text-stone-600" :class="{ 'text-stone-400': times[0] === 'Closed' }">
                  {{ times[0] }}
                </span>
                <div v-else class="space-y-0.5 text-sm text-stone-600">
                  <div v-for="(range, idx) in times" :key="idx">{{ range }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us & Contact -->
      <section id="contact" class="py-24 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <h2 class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">Get in Touch</h2>
              <h3 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Visit or Call Us</h3>
              <p class="text-stone-600 leading-relaxed">
                Ready to plan your next event or discuss decor and management services? Reach out directly via phone or visit our location in Islamabad.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start space-x-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="text-sm font-semibold text-stone-900">Address</h4>
                    <p class="text-sm text-stone-600 mt-0.5">{{ business.address }}</p>
                  </div>
                </div>

                <div class="flex items-start space-x-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="text-sm font-semibold text-stone-900">Phone</h4>
                    <a :href="cleanPhoneHref" class="text-sm text-(--brand) hover:underline mt-0.5 block font-medium">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-4 flex flex-wrap gap-4">
                <a
                  :href="cleanPhoneHref"
                  class="inline-flex items-center justify-center px-6 py-3 rounded-full text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-xs"
                >
                  <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
                  Call {{ business.phone }}
                </a>
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3 rounded-full text-sm font-semibold text-stone-800 bg-white hover:bg-stone-100 border border-stone-300 transition-all shadow-xs"
                >
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 mr-2 text-stone-500" />
                  Get Directions
                </a>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="rounded-2xl overflow-hidden shadow-lg border border-stone-200 aspect-16/10 bg-white">
                <iframe
                  :src="mapEmbedUrl"
                  :title="`Map showing ${business.title}`"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          <div class="space-y-4">
            <h3 class="font-serif text-xl font-bold text-white">{{ business.title }}</h3>
            <p class="text-sm text-stone-400 leading-relaxed">
              {{ business.category }} providing professional event planning and decor services in {{ business.complete_address.borough }}, {{ business.complete_address.city }}.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-xs uppercase tracking-widest text-stone-200 font-semibold">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-xs uppercase tracking-widest text-stone-200 font-semibold">Contact Details</h4>
            <div class="space-y-2 text-sm">
              <p>{{ business.address }}</p>
              <p><a :href="cleanPhoneHref" class="hover:text-white transition-colors">{{ business.phone }}</a></p>
            </div>
          </div>

          <div class="space-y-4">
            <h4 class="text-xs uppercase tracking-widest text-stone-200 font-semibold">Google Listing</h4>
            <p class="text-sm text-stone-400 leading-relaxed">
              Rated 5.0 out of 5 stars across 27 verified Google reviews.
            </p>
            <a
              :href="directionsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center text-sm font-semibold text-white hover:underline"
            >
              View on Google Maps &rarr;
            </a>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 text-center text-xs text-stone-500">
          &copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.
        </div>
      </div>
    </footer>
  </div>
</template>
