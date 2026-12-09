<template>
  <div class="relative min-h-screen overflow-hidden bg-gradient-to-br from-rose-50 via-red-50 to-pink-50">
    <!-- Floating background flags -->
    <div class="pointer-events-none fixed inset-0 overflow-hidden" aria-hidden="true">
      <span
        v-for="(f, i) in floatingFlags"
        :key="i"
        class="floating-flag"
        :style="{ left: f.left + '%', fontSize: f.size + 'rem', animationDuration: f.duration + 's', animationDelay: f.delay + 's' }"
      >{{ mode === 'judge' ? '🚩' : '💚' }}</span>
    </div>

    <div class="relative container mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8 max-w-4xl">
      <!-- Header -->
      <header class="text-center mb-8 sm:mb-12 enter-up">
        <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold text-red-600 mb-3 sm:mb-4 text-shadow">
          <span class="inline-block title-flag">🚩</span> red flag detector
        </h1>
        <div class="h-7 sm:h-8 overflow-hidden">
          <transition name="slide-up" mode="out-in">
            <p :key="taglineIndex" class="text-gray-600 text-base sm:text-lg">
              {{ taglines[taglineIndex] }}
            </p>
          </transition>
        </div>
      </header>

      <!-- Main Card -->
      <div class="bg-white rounded-2xl sm:rounded-3xl border-2 border-gray-200 p-4 sm:p-6 lg:p-8 mb-6 sm:mb-8 shadow-sm hover:shadow-xl transition-shadow duration-500 enter-up" style="animation-delay: 0.15s">
        <!-- Mode Toggle -->
        <div class="flex flex-col items-center mb-6">
          <div class="text-xs text-gray-500 mb-2">choisis ton mode :</div>
          <div class="flex gap-2 sm:gap-3">
            <button
              @click="mode = 'judge'"
              class="px-4 sm:px-6 py-2 text-sm sm:text-base rounded-full font-semibold transition-all duration-300 active:scale-95"
              :class="mode === 'judge' 
                ? 'bg-red-500 text-white shadow-lg scale-105' 
                : 'bg-gray-200 text-gray-600 hover:bg-gray-300'"
            >
              ⚖️ mode juge
            </button>
            <button
              @click="mode = 'defend'"
              class="px-4 sm:px-6 py-2 text-sm sm:text-base rounded-full font-semibold transition-all duration-300 active:scale-95"
              :class="mode === 'defend' 
                ? 'bg-green-500 text-white shadow-lg scale-105' 
                : 'bg-gray-200 text-gray-600 hover:bg-gray-300'"
            >
              🛡️ mode avocat
            </button>
          </div>
        </div>

        <!-- Mode Callout -->
        <div 
          class="mb-4 sm:mb-6 p-3 sm:p-4 rounded-xl border-2 transition-all duration-300"
          :class="mode === 'judge' 
            ? 'bg-red-50 border-red-300' 
            : 'bg-green-50 border-green-300'"
        >
          <transition name="swap" mode="out-in">
          <div :key="mode" class="flex items-start gap-2 sm:gap-3">
            <div class="text-xl sm:text-2xl mode-icon">{{ mode === 'judge' ? '⚖️' : '🛡️' }}</div>
            <div>
              <div class="font-bold mb-1 text-sm sm:text-base" :class="mode === 'judge' ? 'text-red-700' : 'text-green-700'">
                {{ mode === 'judge' ? 'mode juge' : 'mode avocat' }}
              </div>
              <div class="text-xs sm:text-sm" :class="mode === 'judge' ? 'text-red-600' : 'text-green-600'">
                {{ mode === 'judge' 
                  ? 'L’IA juge la situation sans pitié, avec sarcasme. Attends-toi à du cash ! 🔥' 
                  : 'L’IA défend la personne coûte que coûte avec des arguments créatifs. Tout devient positif ! 💪' }}
              </div>
            </div>
          </div>
        </transition>
        </div>

        <!-- Input Area -->
        <div class="mb-4 sm:mb-6">
          <textarea
            v-model="situation"
            :placeholder="placeholders[placeholderIndex]"
            class="w-full h-32 sm:h-40 p-3 sm:p-4 border-2 border-gray-300 rounded-2xl focus:outline-none focus:shadow-lg resize-none text-base sm:text-lg transition-all duration-300"
            :class="mode === 'judge' ? 'focus:border-red-400' : 'focus:border-green-400'"
            :disabled="loading"
            @keydown.meta.enter="judge"
            @keydown.ctrl.enter="judge"
          ></textarea>
          <div class="flex justify-between text-xs text-gray-400 mt-1 px-1">
            <span class="hidden sm:inline">⌘/Ctrl + Entrée pour lancer</span>
            <span class="ml-auto">{{ situation.length }} caractères</span>
          </div>
        </div>

        <!-- Judge Button -->
        <button
          @click="judge"
          :disabled="loading || !situation.trim()"
          class="relative overflow-hidden w-full py-4 sm:py-6 text-xl sm:text-2xl font-bold rounded-2xl transition-all duration-300 transform hover:scale-105 active:scale-95 hover:shadow-xl disabled:opacity-50 disabled:cursor-not-allowed disabled:transform-none disabled:shadow-none"
          :class="[
            mode === 'judge'
              ? 'bg-gradient-to-r from-rose-400 to-rose-500 text-white hover:from-rose-500 hover:to-rose-600'
              : 'bg-gradient-to-r from-green-500 to-emerald-600 text-white hover:from-green-600 hover:to-emerald-700',
            { 'btn-shine': !loading && situation.trim() }
          ]"
        >
          <span v-if="loading" class="inline-flex items-center gap-3">
            <span class="inline-block spin-flag">{{ mode === 'judge' ? '🚩' : '🛡️' }}</span>
            <transition name="slide-up" mode="out-in">
              <span :key="loadingIndex" class="text-lg sm:text-xl">{{ loadingMessages[mode][loadingIndex] }}</span>
            </transition>
          </span>
          <span v-else>{{ mode === 'judge' ? '⚖️ JUGER' : '🛡️ DÉFENDRE' }}</span>
        </button>
      </div>

      <!-- Results -->
      <transition name="fade">
        <div
          v-if="result"
          ref="results"
          class="bg-white rounded-2xl sm:rounded-3xl border-2 border-gray-200 p-4 sm:p-6 lg:p-8 shadow-lg"
          :class="{ 'shake': result.flagCount >= 5 }"
        >
          <!-- Flags Animation -->
          <div class="flex justify-center mb-6 sm:mb-8 space-x-1 sm:space-x-2">
            <div
              v-for="n in 5"
              :key="n"
              class="text-4xl sm:text-5xl lg:text-6xl"
              :class="n <= result.flagCount ? 'flag-on' : 'flag-off'"
              :style="{ animationDelay: `${n * 0.15}s, ${0.9 + n * 0.1}s` }"
            >
              {{ result.flagCount <= 1 ? '🟢' : '🚩' }}
            </div>
          </div>

          <!-- Score -->
          <div class="text-center mb-4 sm:mb-6">
            <div class="text-3xl sm:text-4xl lg:text-5xl font-black mb-2 verdict-pop" :class="getVerdictColor(result.flagCount)">
              {{ result.verdict }}
            </div>
            <div class="text-base sm:text-xl text-gray-600">
              <span class="font-bold tabular-nums">{{ displayedCount }}</span>/5 {{ result.flagCount <= 1 ? 'drapeaux verts ✅' : 'drapeaux rouges 🚩' }}
            </div>
            <!-- Meter -->
            <div class="mt-3 mx-auto max-w-xs h-2 bg-gray-100 rounded-full overflow-hidden">
              <div
                class="h-full rounded-full transition-all duration-1000 ease-out"
                :class="getMeterColor(result.flagCount)"
                :style="{ width: (displayedCount / 5) * 100 + '%' }"
              ></div>
            </div>
          </div>

          <!-- Justification -->
          <div class="bg-gray-50 rounded-2xl p-4 sm:p-6 mb-4 sm:mb-6 enter-up" style="animation-delay: 0.6s">
            <h3 class="text-lg sm:text-xl font-bold text-gray-800 mb-2 sm:mb-3">📝 Analyse :</h3>
            <p class="text-sm sm:text-base text-gray-700 leading-relaxed whitespace-pre-line">{{ result.justification }}</p>
          </div>

          <!-- Share Buttons -->
          <div class="mb-4 enter-up" style="animation-delay: 0.8s">
            <div class="text-sm font-semibold text-gray-600 mb-2 text-center">Partager sur :</div>
            <div class="grid grid-cols-3 gap-2 sm:gap-3">
              <button
                @click="shareWhatsApp"
                class="py-3 px-2 bg-green-500 text-white font-semibold rounded-xl hover:bg-green-600 hover:-translate-y-0.5 active:scale-95 transition-all duration-300 flex items-center justify-center gap-1 text-xs sm:text-sm"
              >
                <span class="text-lg">💬</span>
                <span>WhatsApp</span>
              </button>
              <button
                @click="shareTwitter"
                class="py-3 px-2 bg-black text-white font-semibold rounded-xl hover:bg-gray-800 hover:-translate-y-0.5 active:scale-95 transition-all duration-300 flex items-center justify-center gap-1 text-xs sm:text-sm"
              >
                <span class="text-lg">𝕏</span>
                <span>Twitter</span>
              </button>
              <button
                @click="copyToClipboard(getShareText())"
                class="py-3 px-2 bg-gradient-to-r from-purple-500 to-pink-500 text-white font-semibold rounded-xl hover:from-purple-600 hover:to-pink-600 hover:-translate-y-0.5 active:scale-95 transition-all duration-300 flex items-center justify-center gap-1 text-xs sm:text-sm"
              >
                <span class="text-lg">📋</span>
                <span>Copier</span>
              </button>
            </div>
          </div>

          <!-- Reset Button -->
          <button
            @click="reset"
            class="group w-full py-3 sm:py-4 text-sm sm:text-base bg-gray-200 text-gray-700 font-bold rounded-xl hover:bg-gray-300 active:scale-95 transition-all duration-300"
          >
            <span class="inline-block transition-transform duration-500 group-hover:rotate-180">🔄</span> Nouvelle analyse
          </button>
        </div>
      </transition>

      <!-- Footer -->
      <footer class="text-center mt-8 sm:mt-12 pb-6 sm:pb-8">
        <div class="text-gray-400 text-xs mb-3 max-w-md mx-auto px-4">
          🔒 Aucune donnée personnelle n'est collectée ou stockée. Les analyses sont effectuées en temps réel et ne sont jamais sauvegardées.
        </div>
        <div class="text-gray-500 text-sm">
          © {{ currentYear }} Sarah Maury
        </div>
        <a 
          href="https://instagram.com/sarah_maau" 
          target="_blank"
          rel="noopener"
          class="group text-gray-600 hover:text-red-500 transition-colors duration-300 text-sm inline-flex items-center gap-1 mt-2"
        >
          <span class="inline-block transition-transform duration-300 group-hover:scale-125 group-hover:-rotate-12">📸</span>
          <span>@sarah_maau</span>
        </a>
      </footer>
    </div>

    <!-- Toast -->
    <transition name="toast">
      <div
        v-if="toast"
        class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 bg-gray-900 text-white text-sm font-semibold px-5 py-3 rounded-full shadow-2xl"
      >
        {{ toast }}
      </div>
    </transition>
  </div>
</template>

<script>
import axios from 'axios'

export default {
  name: 'App',
  data() {
    return {
      situation: '',
      loading: false,
      result: null,
      mode: 'judge', // 'judge' or 'defend'
      currentYear: new Date().getFullYear(),
      displayedCount: 0,
      toast: '',
      taglineIndex: 0,
      taglines: [
        "décris la situation, l'IA juge sans pitié",
        'ton crush est-il un danger public ? 🤔',
        'la vérité, rien que la vérité 🔥',
        "l'IA a vu pire. ou pas. 👀"
      ],
      placeholderIndex: 0,
      placeholders: [
        "ex: il/elle a 47 chats et dit que c'est 'normal'...",
        'ex: il/elle répond "mdr" à tous mes messages...',
        'ex: il/elle appelle sa mère 10 fois par jour...',
        "ex: il/elle a liké une photo de son ex de 2016...",
        'ex: il/elle met de l\'ananas sur la pizza...'
      ],
      loadingIndex: 0,
      loadingMessages: {
        judge: [
          'Analyse en cours...',
          'Consultation du tribunal...',
          'Comptage des drapeaux...',
          'Le juge enfile sa robe...',
          'Verdict imminent...'
        ],
        defend: [
          'Préparation de la plaidoirie...',
          'Recherche de circonstances atténuantes...',
          "L'avocat ajuste sa cravate...",
          'Objection, votre honneur !',
          'Plaidoirie imminente...'
        ]
      },
      floatingFlags: Array.from({ length: 14 }, (_, i) => ({
        left: (i * 7.3 + (i % 3) * 11) % 100,
        size: 1 + (i % 4) * 0.4,
        duration: 14 + (i % 5) * 4,
        delay: -(i * 2.7)
      }))
    }
  },
  mounted() {
    this.taglineTimer = setInterval(() => {
      this.taglineIndex = (this.taglineIndex + 1) % this.taglines.length
    }, 3500)
    this.placeholderTimer = setInterval(() => {
      if (!this.situation) {
        this.placeholderIndex = (this.placeholderIndex + 1) % this.placeholders.length
      }
    }, 3000)
  },
  beforeDestroy() {
    clearInterval(this.taglineTimer)
    clearInterval(this.placeholderTimer)
    clearInterval(this.loadingTimer)
    clearInterval(this.countTimer)
    clearTimeout(this.toastTimer)
  },
  watch: {
    loading(isLoading) {
      clearInterval(this.loadingTimer)
      this.loadingIndex = 0
      if (isLoading) {
        this.loadingTimer = setInterval(() => {
          this.loadingIndex = (this.loadingIndex + 1) % this.loadingMessages[this.mode].length
        }, 1200)
      }
    },
    result(newResult) {
      clearInterval(this.countTimer)
      this.displayedCount = 0
      if (!newResult) return
      // Count up the score
      this.countTimer = setInterval(() => {
        if (this.displayedCount >= newResult.flagCount) {
          clearInterval(this.countTimer)
        } else {
          this.displayedCount++
        }
      }, 180)
      // Scroll the result into view
      this.$nextTick(() => {
        if (this.$refs.results) {
          this.$refs.results.scrollIntoView({ behavior: 'smooth', block: 'start' })
        }
      })
    }
  },
  methods: {
    showToast(message) {
      clearTimeout(this.toastTimer)
      this.toast = message
      this.toastTimer = setTimeout(() => { this.toast = '' }, 2500)
    },

    toggleMode() {
      this.mode = this.mode === 'judge' ? 'defend' : 'judge'
      this.result = null
    },

    async judge() {
      if (!this.situation.trim() || this.loading) return

      this.loading = true
      this.result = null

      try {
        // Check for easter eggs first
        const easterEggResult = this.checkEasterEggs(this.situation)
        if (easterEggResult) {
          await new Promise(resolve => setTimeout(resolve, 1500)) // Simulate API delay
          this.result = easterEggResult
          this.loading = false
          return
        }

        // Call backend API
        const prompt = this.mode === 'judge' 
          ? this.getJudgePrompt(this.situation)
          : this.getDefendPrompt(this.situation)

        // Utilise l'URL de l'API en production, localhost en dev
        const apiUrl = import.meta.env.PROD 
          ? '/api/analyze'
          : 'http://localhost:3001/api/analyze'
        
        const response = await axios.post(apiUrl, { prompt })

        const content = response.data.content
        this.result = this.parseResponse(content)
      } catch (error) {
        console.error('Error:', error)
        this.result = {
          flagCount: 3,
          verdict: 'ERREUR SYSTÈME',
          justification: `Impossible de contacter l'IA. ${error.response?.data?.error || error.message}\n\nVérifie que ta clé API est configurée dans le fichier .env`
        }
      } finally {
        this.loading = false
      }
    },

    checkEasterEggs(text) {
      const lowerText = text.toLowerCase()
      
      // Easter egg: "ma mère" / "ma mere"
      if (lowerText.includes('ma mère') || lowerText.includes('ma mere') || lowerText.includes('ma maman')) {
        return {
          flagCount: 5,
          verdict: 'RED FLAG ATOMIQUE',
          justification: '🚨 ALERTE MAXIMALE 🚨\n\nLes problèmes avec la belle-mère sont un classique universel. C\'est mathématique : si ça commence maintenant, imagine dans 10 ans. Les statistiques sont formelles : 99,9% des histoires qui commencent par "ma mère" finissent en drame familial.\n\nConclusion : Fuis. Ou achète une maison à 500km minimum.'
        }
      }

      // Easter egg: "crypto"
      if (lowerText.includes('crypto') || lowerText.includes('bitcoin') || lowerText.includes('nft')) {
        return {
          flagCount: 4,
          verdict: 'SUSPECT PAR DÉFAUT',
          justification: '💰 ALERTE FINANCIÈRE 💰\n\nLe mot "crypto" déclenche automatiquement 4 drapeaux. C\'est la règle. Soit c\'est un génie incompris qui sera milliardaire (0,001% de chances), soit c\'est quelqu\'un qui va te parler de "la blockchain" à chaque repas de famille.\n\nLe risque : Te réveiller un jour avec tous tes meubles vendus pour "investir dans le prochain Dogecoin".\n\nVerdict : Méfiance niveau maximum.'
        }
      }

      // Easter egg: "horoscope" / "astrologie"
      if (lowerText.includes('horoscope') || lowerText.includes('astrologie') || lowerText.includes('signe astrologique')) {
        return {
          flagCount: 3,
          verdict: 'LÉGÈREMENT SUSPECT',
          justification: '✨ ANALYSE COSMIQUE ✨\n\nL\'astrologie, c\'est mignon... jusqu\'au moment où tu découvres que vos signes sont "incompatibles" et que c\'est une raison valable pour annuler un rendez-vous.\n\nLe vrai danger : Les décisions importantes basées sur la position de Mercure. "Désolé, je peux pas déménager, Saturne est rétrograde."\n\nMais bon, ça reste gérable. Juste... ne prévois rien d\'important pendant la pleine lune.'
        }
      }

      // Easter egg: "ex"
      if (lowerText.match(/\bex\b/) || lowerText.includes('ancien') && (lowerText.includes('copain') || lowerText.includes('copine'))) {
        return {
          flagCount: 4,
          verdict: 'ZONE DANGEREUSE',
          justification: '💔 ALERTE EX 💔\n\nLes ex, c\'est comme les zombies : ils reviennent toujours. Si c\'est mentionné dès maintenant, c\'est que le chapitre n\'est PAS fermé.\n\nScénarios possibles :\n- "On est restés amis" (traduction : drama garanti)\n- "Je dois récupérer mes affaires" (ça fait 3 ans)\n- "C\'est compliqué" (non, c\'est juste pas fini)\n\nPronostic : 85% de chances de te retrouver dans un triangle amoureux que tu n\'as pas demandé.'
        }
      }

      return null
    },

    getJudgePrompt(situation) {
      return `Tu es un détecteur de red flags ULTRA SARCASTIQUE et sans filtre. Tu juges les situations relationnelles avec un humour noir et des punchlines qui font mouche. Réponds EXACTEMENT dans ce format :

SCORE: [nombre de 0 à 5]
VERDICT: [un titre PERCUTANT et SARCASTIQUE comme "RED FLAG ATOMIQUE 💥" / "FUIS PENDANT QU'IL EST TEMPS" / "SUSPECT NIVEAU MAXIMUM" / "MOUAIS... BONNE CHANCE" / "T'ES PARANO, CALME-TOI"]
JUSTIFICATION: [3-5 phrases SARCASTIQUES et DRÔLES. Utilise l'ironie, les comparaisons absurdes, les émojis bien placés. Sois cash mais hilarant. Fais des références pop culture si pertinent.]

Situation : ${situation}

Échelle de jugement :
- 5 drapeaux = DANGER IMMÉDIAT, sauve ta vie
- 4 drapeaux = Très très suspect, réfléchis bien
- 3 drapeaux = Ça sent pas bon, surveille ça
- 2 drapeaux = Léger doute, mais bon...
- 1 drapeau = Probablement rien, t'es parano
- 0 drapeau = Totalement sain, marie-toi demain

Ton style : Sarcastique, direct, drôle, sans pitié. Tu es là pour JUGER, pas pour ménager les sentiments. Utilise l'humour noir et l'ironie. Fais des comparaisons absurdes mais parlantes.`
    },

    getDefendPrompt(situation) {
      return `Tu es un AVOCAT DE LA DÉFENSE ACHARNÉ et PASSIONNÉ. Tu DÉFENDS ton client COÛTE QUE COÛTE avec des arguments créatifs, absurdes mais étonnamment convaincants. Tu RENTRES DEDANS, tu retournes TOUT en positif. Réponds EXACTEMENT dans ce format :

SCORE: [nombre de 0 à 2 maximum, car tu DÉFENDS]
VERDICT: [un titre POSITIF et CONVAINCU comme "TOTALEMENT INNOCENT ! 😇" / "C'EST ADORABLE EN FAIT 💕" / "GÉNIE INCOMPRIS" / "VISIONNAIRE" / "PARFAITEMENT NORMAL"]
JUSTIFICATION: [3-5 phrases PASSIONNÉES qui DÉFENDENT la personne. Utilise des arguments créatifs, retourne la situation, trouve des excuses improbables mais drôles. Sois CONVAINCANT et ENTHOUSIASTE. Utilise des émojis positifs.]

Situation : ${situation}

Ton rôle :
- Tu es l'AVOCAT, tu DOIS défendre bec et ongles
- RETOURNE chaque point négatif en qualité
- Trouve des EXCUSES créatives et improbables
- Utilise des comparaisons flatteuses
- Sois PASSIONNÉ et CONVAINCU
- Maximum 2 drapeaux (et encore, c'est déjà trop)

Exemples de défense :
- 47 chats ? "Preuve d'une empathie hors du commun et d'une capacité à gérer le chaos digne d'un CEO de startup ! 🐱✨"
- Parle à sa mère 10x/jour ? "Relations familiales solides = stabilité émotionnelle. C'est un ATOUT ! 👨‍👩‍👦💪"
- Investit dans la crypto ? "Visionnaire qui comprend l'économie du futur. Vous êtes juste jaloux ! 🚀💎"

Ton style : Passionné, convaincant, créatif, DÉFENSIF. Tu es là pour SAUVER ton client, pas pour juger !`
    },

    parseResponse(content) {
      const lines = content.split('\n')
      let flagCount = 3
      let verdict = 'VERDICT MYSTÉRIEUX'
      let justification = content

      // Parse avec regex plus flexible pour gérer les espaces
      const scoreMatch = content.match(/SCORE\s*:\s*(\d+)/i)
      if (scoreMatch) {
        flagCount = parseInt(scoreMatch[1])
      }

      const verdictMatch = content.match(/VERDICT\s*:\s*(.+?)(?:\n|$)/i)
      if (verdictMatch) {
        verdict = verdictMatch[1].trim()
      }

      const justifMatch = content.match(/JUSTIFICATION\s*:\s*(.+)/is)
      if (justifMatch) {
        justification = justifMatch[1].trim()
      }

      return {
        flagCount: Math.max(0, Math.min(5, flagCount)),
        verdict,
        justification
      }
    },

    getVerdictColor(count) {
      if (count >= 5) return 'text-red-600'
      if (count >= 4) return 'text-orange-600'
      if (count >= 3) return 'text-yellow-600'
      if (count >= 2) return 'text-blue-600'
      return 'text-green-600'
    },

    getMeterColor(count) {
      if (count >= 5) return 'bg-red-500'
      if (count >= 4) return 'bg-orange-500'
      if (count >= 3) return 'bg-yellow-500'
      if (count >= 2) return 'bg-blue-500'
      return 'bg-green-500'
    },

    getShareText() {
      return `🚩 red flag detector\n\n${this.result.verdict}\n${this.result.flagCount}/5 drapeaux\n\n${this.result.justification}\n\n👉 Teste ton crush sur redflag.app`
    },

    shareWhatsApp() {
      const text = this.getShareText()
      const url = `https://wa.me/?text=${encodeURIComponent(text)}`
      window.open(url, '_blank')
    },

    shareTwitter() {
      const text = `🚩 ${this.result.verdict}\n${this.result.flagCount}/5 drapeaux\n\n👉 Teste ton crush sur redflag.app`
      const url = `https://twitter.com/intent/tweet?text=${encodeURIComponent(text)}`
      window.open(url, '_blank')
    },

    copyToClipboard(text) {
      navigator.clipboard.writeText(text).then(() => {
        this.showToast('✅ Verdict copié dans le presse-papier !')
      }).catch(() => {
        this.showToast('❌ Impossible de copier. Sélectionne le texte manuellement.')
      })
    },

    reset() {
      this.situation = ''
      this.result = null
    }
  }
}
</script>

<style scoped>
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.5s, transform 0.5s;
}
.fade-enter, .fade-leave-to {
  opacity: 0;
  transform: translateY(20px);
}

/* Tagline / loading text rotation */
.slide-up-enter-active, .slide-up-leave-active {
  transition: opacity 0.3s, transform 0.3s;
}
.slide-up-enter {
  opacity: 0;
  transform: translateY(100%);
}
.slide-up-leave-to {
  opacity: 0;
  transform: translateY(-100%);
}

/* Mode callout swap */
.swap-enter-active, .swap-leave-active {
  transition: opacity 0.2s, transform 0.2s;
}
.swap-enter {
  opacity: 0;
  transform: translateX(-12px);
}
.swap-leave-to {
  opacity: 0;
  transform: translateX(12px);
}
.swap-enter-active .mode-icon {
  animation: icon-bounce 0.5s ease-out;
}

/* Toast */
.toast-enter-active, .toast-leave-active {
  transition: opacity 0.3s, transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.toast-enter, .toast-leave-to {
  opacity: 0;
  transform: translate(-50%, 20px);
}

/* Page entrance */
.enter-up {
  animation: enter-up 0.6s ease-out backwards;
}

/* Title flag */
.title-flag {
  transform-origin: bottom left;
  animation: title-wave 2.5s ease-in-out infinite;
}

/* Floating background flags */
.floating-flag {
  position: absolute;
  bottom: -3rem;
  opacity: 0.12;
  animation: float-up linear infinite;
}

/* Loading spinner */
.spin-flag {
  animation: spin-flag 0.9s ease-in-out infinite;
}

/* Shine sweep on main button */
.btn-shine::after {
  content: '';
  position: absolute;
  top: 0;
  left: -75%;
  width: 50%;
  height: 100%;
  background: linear-gradient(120deg, transparent, rgba(255, 255, 255, 0.35), transparent);
  transform: skewX(-20deg);
  animation: shine 3s ease-in-out infinite;
}

/* Result flags: pop in one by one, then wave */
.flag-on {
  animation: flag-pop 0.5s cubic-bezier(0.34, 1.56, 0.64, 1) backwards,
    flag-wave 1s ease-in-out infinite;
}
.flag-off {
  opacity: 0.2;
  animation: flag-pop-dim 0.5s ease-out backwards;
}

.verdict-pop {
  animation: verdict-pop 0.6s cubic-bezier(0.34, 1.56, 0.64, 1) 0.4s backwards;
}

.shake {
  animation: shake 0.5s ease-in-out 1.2s;
}

@keyframes enter-up {
  from { opacity: 0; transform: translateY(24px); }
  to { opacity: 1; transform: translateY(0); }
}
@keyframes title-wave {
  0%, 60%, 100% { transform: rotate(0deg); }
  70% { transform: rotate(-14deg); }
  80% { transform: rotate(10deg); }
  90% { transform: rotate(-6deg); }
}
@keyframes float-up {
  from { transform: translateY(0) rotate(0deg); }
  to { transform: translateY(-115vh) rotate(25deg); }
}
@keyframes spin-flag {
  0%, 100% { transform: rotate(-20deg) scale(1); }
  50% { transform: rotate(20deg) scale(1.2); }
}
@keyframes shine {
  0% { left: -75%; }
  40%, 100% { left: 130%; }
}
@keyframes icon-bounce {
  0% { transform: scale(0.5); }
  60% { transform: scale(1.25); }
  100% { transform: scale(1); }
}
@keyframes flag-pop {
  from { opacity: 0; transform: translateY(-30px) scale(0.3) rotate(-30deg); }
  to { opacity: 1; transform: translateY(0) scale(1) rotate(0deg); }
}
@keyframes flag-pop-dim {
  from { opacity: 0; transform: scale(0.3); }
  to { opacity: 0.2; transform: scale(1); }
}
@keyframes flag-wave {
  0%, 100% { transform: rotate(0deg) scale(1); }
  25% { transform: rotate(-10deg) scale(1.05); }
  75% { transform: rotate(10deg) scale(1.05); }
}
@keyframes verdict-pop {
  from { opacity: 0; transform: scale(0.6); }
  to { opacity: 1; transform: scale(1); }
}
@keyframes shake {
  0%, 100% { transform: translateX(0); }
  20%, 60% { transform: translateX(-8px); }
  40%, 80% { transform: translateX(8px); }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation: none !important;
    transition-duration: 0.01ms !important;
  }
  .floating-flag { display: none; }
}
</style>
