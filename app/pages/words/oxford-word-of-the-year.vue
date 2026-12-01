<template>
  <div>
    <Navbar />

    <main class="word-of-year-page">
      <header class="page-header">
        <p class="eyebrow">Oxford Languages</p>
        <h1>Oxford Word of the Year</h1>
        <p class="subtitle">
          The Oxford Word of the Year reflects the language and cultural conversations that shaped each year.
        </p>

        <label class="search-label" for="word-of-year-search">Search by year or word</label>
        <input
          id="word-of-year-search"
          v-model="searchQuery"
          class="search-input"
          type="search"
          placeholder="Try 2024 or brain rot..."
        >
      </header>

      <section class="archive" aria-label="Oxford Words of the Year archive">
        <p v-if="filteredSelections.length === 0" class="no-results">
          No matching Oxford Word of the Year selections found.
        </p>

        <div v-else class="archive-grid">
          <article
            v-for="item in filteredSelections"
            :key="item.year"
            class="year-card"
          >
            <time :datetime="String(item.year)">{{ item.year }}</time>
            <h2>
              <a v-if="item.link" :href="item.link">{{ item.word }}</a>
              <template v-else>{{ item.word }}</template>
            </h2>
            <p v-if="item.meaning" class="word-meaning">{{ item.meaning }}</p>
            <p v-if="item.note" class="selection-note">{{ item.note }}</p>
          </article>
        </div>
      </section>
    </main>
  </div>
</template>

<script setup>
import { computed, ref } from 'vue'
import Navbar from '~/components/Navbar.vue'
import { createPageSeoHead } from '~/utils/pageSeo'

const searchQuery = ref('')

const selections = [
  { year: 2026, word: 'slopaganda', meaning: 'Low-quality AI-generated propaganda spread online', link: 'https://wordsfromlife.com/words/slopaganda' },
  { year: 2025, word: 'rage bait', meaning: 'Online content deliberately designed to provoke anger and increase engagement.' },
  { year: 2024, word: 'brain rot', meaning: 'The perceived decline of mental or intellectual condition, often associated with excessive low-quality online content.' },
  { year: 2023, word: 'rizz', meaning: 'Style, charm, or attractiveness—especially the ability to attract a romantic partner.' },
  { year: 2022, word: 'goblin mode', meaning: 'A deliberately unpolished or self-indulgent way of behaving and rejecting social expectations.' },
  { year: 2021, word: 'vax', meaning: 'A vaccine or the act of vaccinating, especially against COVID-19.' },
  { year: 2020, word: 'No single word selected', meaning: 'Oxford highlighted the unusual breadth of language associated with 2020.', note: 'Remotely, unmute, and systemic racism were among the words spotlighted.' },
  { year: 2019, word: 'climate emergency', meaning: 'A situation requiring urgent action to reduce or halt climate change and avoid dangerous environmental impacts.' },
  { year: 2018, word: 'toxic', meaning: 'Poisonous or harmful; in 2018 it was also used broadly for damaging people, situations, and cultures.' },
  { year: 2017, word: 'youthquake', meaning: 'A significant political or cultural change driven by the actions or influence of young people.' },
  { year: 2016, word: 'post-truth', meaning: 'Relating to circumstances in which objective facts have less influence on public opinion than appeals to emotion or belief.' },
  { year: 2015, word: 'emoji', meaning: 'A digital image or icon used in electronic communication to express an idea or emotion.' },
  { year: 2014, word: 'vape', meaning: 'To inhale and exhale vapour produced by an electronic cigarette or similar device.' },
  { year: 2013, word: 'selfie', meaning: 'A photograph that one has taken of oneself, usually shared on social media.' },
  { year: 2012, word: 'GIF / omnishambles', meaning: 'GIF: a compressed digital image format. Omnishambles: a situation that is a complete and chaotic mess.', note: 'Separate U.S. and U.K. selections' },
  { year: 2011, word: 'squeezed middle', meaning: 'Middle-income people who feel their living standards are declining while the cost of essentials rises.' },
  { year: 2010, word: 'refudiate / big society', meaning: 'Refudiate: a blend of “refuse” and “repudiate.” Big Society: a political idea about transferring more public functions to communities.', note: 'Separate U.S. and U.K. selections' },
  { year: 2009, word: 'unfriend / simples', meaning: 'Unfriend: to remove someone from a social-networking site’s list of friends. Simples: used as a humorous expression meaning “easy.”', note: 'Separate U.S. and U.K. selections' },
  { year: 2008, word: 'hypermiling / credit crunch', meaning: 'Hypermiling: driving techniques used to maximize fuel efficiency. Credit crunch: a severe shortage of money or credit in the economy.', note: 'Separate U.S. and U.K. selections' },
  { year: 2007, word: 'locavore / carbon footprint', meaning: 'Locavore: a person who mainly eats food produced locally. Carbon footprint: the total greenhouse-gas emissions associated with a person or activity.', note: 'Separate U.S. and U.K. selections' },
  { year: 2006, word: 'carbon-neutral / bovvered', meaning: 'Carbon-neutral: making no net addition to atmospheric carbon dioxide. Bovvered: a dialect form of “bothered,” meaning concerned or troubled.', note: 'Separate U.S. and U.K. selections' },
  { year: 2005, word: 'podcast / sudoku', meaning: 'Podcast: a digital audio programme available for downloading or streaming. Sudoku: a number puzzle based on placing digits in a grid.', note: 'Separate U.S. and U.K. selections' },
  { year: 2004, word: 'chav', meaning: 'A derogatory British term for a person stereotyped as having low social status and poor taste.' }
]

const filteredSelections = computed(() => {
  const query = searchQuery.value.trim().toLowerCase()
  if (!query) return selections

  return selections.filter(item =>
    `${item.year} ${item.word} ${item.meaning || ''} ${item.note || ''}`.toLowerCase().includes(query)
  )
})

useHead(createPageSeoHead({
  title: 'Oxford Word of the Year: 2004–2026',
  description: 'Explore Oxford Word of the Year selections from 2004 to 2026, including special selections and U.S. and U.K. choices.',
  path: '/words/oxford-word-of-the-year',
  lang: 'en',
  type: 'article',
  breadcrumbs: [
    { name: 'Home', path: '/' },
    { name: 'Words', path: '/words' },
    { name: 'Oxford Word of the Year', path: '/words/oxford-word-of-the-year' }
  ]
}))
</script>

<style scoped>
.word-of-year-page {
  max-width: 1040px;
  margin: 0 auto;
  padding: 1.5rem 1rem 4rem;
}

.page-header {
  max-width: 760px;
  margin: 0 auto 2.25rem;
  text-align: center;
}

.eyebrow {
  margin: 0 0 0.25rem;
  color: #64748b;
  font-size: 0.85rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

.page-header h1 {
  margin-bottom: 0.75rem;
}

.subtitle {
  margin: 0 auto 1.5rem;
  color: #475569;
  font-size: 1.1rem;
}

.search-label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 700;
}

.search-input {
  width: min(100%, 520px);
  padding: 0.75rem 1rem;
  border: 1px solid #bbb;
  border-radius: 4px;
  font: inherit;
}

.archive-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
}

.year-card {
  min-height: 150px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 1.25rem;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  background: #fff;
  box-shadow: 0 4px 12px rgba(15, 23, 42, 0.06);
  text-align: center;
}

.year-card time {
  color: #64748b;
  font-size: 0.95rem;
  font-weight: 700;
}

.year-card h2 {
  margin: 0.35rem 0 0.25rem;
  color: #1e293b;
  font-size: 1.45rem;
  line-height: 1.25;
  overflow-wrap: anywhere;
}

.word-meaning {
  margin: 0.35rem 0 0;
  color: #334155;
  font-size: 0.92rem;
  line-height: 1.45;
}

.selection-note {
  margin: 0.25rem 0 0;
  color: #64748b;
  font-size: 0.88rem;
  line-height: 1.4;
}

.no-results {
  text-align: center;
  padding: 2rem 1rem;
}

@media (max-width: 600px) {
  .word-of-year-page {
    padding-inline: 0.75rem;
  }

  .archive-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .year-card {
    min-height: 140px;
    padding: 0.9rem 0.65rem;
  }

  .year-card h2 {
    font-size: 1.15rem;
  }
}
</style>
