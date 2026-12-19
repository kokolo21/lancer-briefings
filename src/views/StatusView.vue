<template>
	<div id="status" :class="{ animate: animateView }" :style="{ 'animation-delay': animationDelay }"
		class="content-container">
		<section id="missions" class="section-container" :style="{ 'animation-delay': animationDelay }">
			<div class="section-header clipped-medium-backward">
				<img src="/icons/campaign.svg" />
				<h1>Registro de Misiones</h1>
			</div>
			<div class="section-content-container">
				<div class="mission-list-container">
					<Mission v-for="item in missions" :key="item.slug" :mission="item" :selected="missionSlug"
						@click="selectMission(item.slug)" />
				</div>
			</div>
		</section>
		<section id="assignment" class="section-container" :style="{ 'animation-delay': animationDelay }">
			<div class="section-header clipped-medium-backward">
				<img src="/icons/deployable.svg" />
				<h1>Asignación Actual</h1>
			</div>
			<div class="section-content-container">
				<vue-markdown-it :source="missionMarkdown" class="markdown" />
			</div>
		</section>
		<div class="status-side-column">
		<section id="reserves" class="section-container" :style="{ 'animation-delay': animationDelay }">
			<div class="section-header clipped-medium-backward">
				<img src="/icons/squad.svg" />
				<h1>Reservas</h1>
			</div>
			<div class="section-content-container">
				<div class="reserves-list-container">
					<Reserve v-for="item in reserves" :key="item.name" :reserve="item" :pilots="pilots" />
				</div>
			</div>
		</section>
		<section id="clocks" class="section-container" :style="{ 'animation-delay': animationDelay }">
			<div class="section-header clipped-medium-backward">
				<img src="/icons/protocol.svg" />
				<h1>Relojes</h1>
			</div>
			<div class="section-content-container">
				<div class="clocks-list-container">
					<Clock v-for="item in clocks" :key="item.name" :clock="item" :animate="animate"
						:animation-delay="clockAnimationDelay" />
				</div>
			</div>
		</section>
		</div>
	</div>
</template>

<script>
import { VueMarkdownIt } from '@f3ve/vue-markdown-it';
import Mission from "@/components/Mission.vue";
import Event from "@/components/Event.vue";
import Clock from "@/components/Clock.vue";
import Reserve from "@/components/Reserve.vue";

export default {
	components: {
		VueMarkdownIt,
		Mission,
		Event,
		Clock,
		Reserve,
	},
	props: {
		animate: {
			type: Boolean,
			required: true,
		},
		initialSlug: {
			type: String,
			required: true,
		},
		missions: {
			type: Array,
			required: true,
		},
		events: {
			type: Array,
			required: true,
		},
		pilots: {
			type: Array,
			required: true,
		},
		clocks: {
			type: Array,
			required: true,
		},
		reserves: {
			type: Array,
			required: true,
		},
	},
	data() {
		return {
			missionSlug: this.initialSlug,
			animateView: this.animate,
			animationDelay: "1.75s",
			clockAnimationDelay: "2500",
			missionMarkdown: "",
		};
	},
	computed: {},
	created() {
		this.setAnimate();
		this.setClockAnimateDelay();
	},
	beforeUpdate() {
		// initial set
		this.selectMission(this.missionSlug);
	},
	mounted() {
		// need to set on re-mount
		if (this.missions.length > 0) {
			this.selectMission(this.missions[0].slug);
		}
	},
	methods: {
		selectMission(slug) {
			this.missionSlug = slug;
			let m = this.missions.find(x => x.slug === this.missionSlug);
			if (m) this.missionMarkdown = m.content;
		},
		setAnimate() {
			if (this.animate) {
				this.animateView = true;
			}
			let statusAnimated = window.sessionStorage.getItem("statusAnimated");
			if (statusAnimated) {
				this.animationDelay = "0s";
			}
			if (statusAnimated === null) {
				window.sessionStorage.setItem("statusAnimated", true);
			}
		},
		setClockAnimateDelay() {
			let delayToFloat = parseFloat(this.animationDelay.replace("s", ""));
			let finalClockDelay = delayToFloat * 600 + 600;
			this.clockAnimationDelay = finalClockDelay.toString();
		},
	},
};
</script>

<style scoped>
#status.content-container {
	box-sizing: border-box;
	width: 100%;
	min-height: 100%;
	height: 100%;
	padding: 24px;
	display: grid;
	grid-template-columns: minmax(270px, 1.1fr) minmax(360px, 2.2fr) minmax(240px, 1fr);
	gap: 20px;
	align-items: stretch;
}

#status section.section-container,
#status section.section-container#missions,
#status section.section-container#assignment,
#status section.section-container#reserves,
#status section.section-container#clocks {
	width: 100%;
	min-width: 0;
	margin: 0;
	height: auto;
	min-height: 0;
	display: flex;
	flex-direction: column;
}

#status section.section-container#missions,
#status section.section-container#assignment {
	height: calc(100vh - 96px - 48px);
}

#status .section-content-container {
	flex: 1 1 auto;
	min-height: 0;
	display: flex;
	flex-direction: column;
	overflow: hidden;
}

#status .mission-list-container,
#status .reserves-list-container,
#status .clocks-list-container,
#status #assignment .markdown {
	flex: 1 1 auto;
	height: auto;
	min-height: 0;
	overflow-y: auto;
}

#status .status-side-column {
	display: grid;
	grid-template-rows: 1fr 1fr;
	gap: 20px;
	min-width: 0;
	height: calc(100vh - 96px - 48px);
}

#status .section-header {
	padding-left: 12px;
	padding-right: 52px;
	gap: 10px;
	align-items: center;
	overflow: hidden;
	box-sizing: border-box;
}

#status .section-header img {
	width: 30px;
	height: 30px;
	flex-shrink: 0;
}

#status .section-header h1 {
	min-width: 0;
	white-space: nowrap;
	overflow: hidden;
	text-overflow: ellipsis;
	font-size: clamp(16px, 1.25vw, 24px);
	letter-spacing: 0.06em;
	line-height: 1;
}

@media (max-width: 1200px) {
	#status.content-container {
		height: auto;
		grid-template-columns: minmax(220px, 1fr) minmax(320px, 2fr);
	}

	#status section.section-container#missions,
	#status section.section-container#assignment {
		height: 70vh;
		min-height: 420px;
	}

	#status .status-side-column {
		grid-column: 1 / -1;
		grid-template-rows: none;
		grid-template-columns: 1fr 1fr;
		height: 320px;
	}
}

@media (max-width: 820px) {
	#status.content-container {
		grid-template-columns: 1fr;
	}

	#status section.section-container#missions,
	#status section.section-container#assignment {
		height: auto;
		max-height: 60vh;
		min-height: 280px;
	}

	#status .status-side-column {
		grid-template-columns: 1fr;
		height: auto;
	}

	#status section.section-container#reserves,
	#status section.section-container#clocks {
		height: 280px;
	}
}
</style>
