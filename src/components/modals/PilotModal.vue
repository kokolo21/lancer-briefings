<template>
	<div class="pilot-modal">
		<div class="pilot-header-container">
			<div class="section-header clipped-medium-backward-bio">
				<img src="/icons/pilot.svg" />
				<h1>{{ pilot.name }} [{{ pilot.callsign || '—' }}]</h1>
			</div>
			<div class="rhombus-back">&nbsp;</div>
		</div>
		<div class="pilot markdown">
			<div v-html="getHistory()"/>
		</div>
	</div>
	<div class="pilot-modal portrait">
		<div class="pilot-header-container">
			<div class="section-header clipped-medium-backward-pilot">
				<img src="/icons/portrait.svg" />
				<h1>Ilustración del Piloto</h1>
			</div>
			<div class="rhombus-back">&nbsp;</div>
		</div>
		<div class="pilot">
			<img v-if="pilotPortrait" :src="pilotPortrait" class="portrait" />
		</div>
	</div>
</template>

<script>
import { VueMarkdownIt } from '@f3ve/vue-markdown-it';

export default {
	components: {
		VueMarkdownIt,
	},
	inheritAttrs: false,
	props: {
		pilot: {
			type: Object,
			required: true,
		},
	},
	data() {
		return {
			markdownHtml: true,
		};
	},
	computed: {
    pilotPortrait() {
      if (this.pilot.img?.cloud_portrait) return this.pilot.img.cloud_portrait
      if (this.pilot.callsign) return `/pilots/${this.pilot.callsign.toUpperCase()}.webp`
      return ''
    },
    mechPortrait() {
      if (this.pilot.callsign) return `/mechs/${this.pilot.callsign}.webp`
      return this.pilot.mechs?.[0]?.frameData?.image_url || ''
    },
	},
	methods: {
		getHistory(){
			if (this.pilot.history === ""){
				return `<p> <h2> [ERR: REDACTED] </h2> </p>`
			}

			let response = "<p>"
			
			if (this.pilot.text_appearance !== ""){
				response += `<h2>APARIENCIA</h2> ${this.pilot.text_appearance} </hr>`;
			}

			if (this.pilot.history !== ""){
				response += `<h2>HISTORIAL</h2> ${this.pilot.history} </hr>`;
			}

			response += "</p>"

			return response;
		}
	},
};
</script>