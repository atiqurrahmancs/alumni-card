<template>
  <div class="p-6 flex justify-center bg-gray-200">
    <div class="w-full max-w-5xl grid gap-8">
      <template v-for="(founder, index) in foundersData"
        :key="index"
      >
        <FounderMemberCard 
          :founder="founder"
        />
      </template>
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue'
import FounderMemberCard from '@/components/FounderMemberCard.vue';
const foundersData = reactive([
  { 
    img: 'https://genesisalumni.info/images/sujan.jpg', 
    title: 'আহবায়ক', 
    name: 'ডাঃ সুজন শরীফ', 
    designation: 'MBBS, MS (Neurosurgery) \n Neurosurgeon, DMCH', 
    quote: '🌿জেনেসিস অ্যালামনাই একটি জেনেসিস পরিবার \! \n সময় ও অভিজ্ঞতার আলোকে, জেনেসিস অ্যালামনাই আজ একটি শক্তিশালী আইডেন্টিটিতে রূপ নিয়েছে\।\n আমরা বিশ্বাস করি, জেনেসিস পরিবার হবে প্রতিটি ডাক্তারের আত্মবিশ্বাস, ঐক্য ও পেশাগত মর্যাদার প্রতীক\।\n— জেনেসিস অ্যালামনাই\n\“Together we grow, together we shine.\” ✨'
  },
  { 
    img: 'https://genesisalumni.info/images/saiful.png',
    title: 'সদস্য সচিব',
    name: 'ডাঃ সাইফুল ইসলাম সোর্ড',
    designation: 'MBBS, MS (Neurosurgery)',
    quote: 'Together for healing, learning and leading.' 
  },
  { 
    img: 'https://genesisalumni.info/images/fakhrul.jpg',
    title: 'যুগ্ম সদস্য সচিব', 
    name: 'ডাঃ ফখরুল হাসান', 
    designation: 'MBBS, MD (Cardiology), \n Assistant Register (NICBD)', 
    quote: '\"প্রতিটি চিকিৎসকের স্বপ্ন পূরণে জেনেসিস এলামনাই কাজ করবে সব সময় - স্বপ্ন দেখি, স্বপ্ন বুনি\"' 
  },
  { 
    img: 'https://genesisalumni.info/images/sohel.jpg', 
    title: 'যুগ্ম সদস্য সচিব', 
    name: 'ডাঃ আব্দুল আজিজ সোহেল', 
    designation: 'BDS (DDC), MS (Orthodontics) BMU', 
    quote: 'একবার জেনেসিস \nসারাজীবন আইডেন্টিটি।  \nজেনেসিস কোনো সেন্টার নয়। জেনেসিস ১ টি আইডেন্টিটিতে পরিনত হয়েছে । আমি বিশ্বাস করি, জেনেসিস প্রতিটি ডক্টরের প্রতিষ্ঠান হিসেবে পরিনত হবে ইনশাআল্লাহ ।' 
  },
  { 
    img: 'https://genesisalumni.info/images/defaultdoctor.png', 
    title: 'সদস্য', 
    name: 'ডাঃ কে এম শরীফুল ইসলাম', 
    designation: 'MBBS, FCPS (Part-II)', 
    quote: 'জেনেসিস অ্যালামনাই আমাদের পেশাগত বন্ধনের প্রতীক, \nযেখানে প্রত্যেকে আলাদা আলো, আর একত্রে আমরা সূর্য \।\n"Together we care, connect, and create the future".' 
  },
  { 
    img: 'https://genesisalumni.info/images/dipu.jpg', 
    title: 'সদস্য', 
    name: 'ডাঃ আসমা ফারুকী দিপু', 
    designation: 'MBBS, MS (Phase B), MRCOG Part A (UK)', 
    quote: 'চলন্ত জীবনে জ্বলন্ত অগ্নির মত জ্বলতে জেনেসিস আলামনাই এর আলো সাহায্য করবে কত শত প্রানকে, এক সাথে পথ চলে মানুষের পাশে দাড়ানোর নির্ভরযোগ্য একটি ডাক্তার পরিবার হবে জেনেসিস অ্যালামনায়।' }
])
</script>

<style scoped>
</style>