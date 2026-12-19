<template>
	<div id="mapView" :class="{ animate: animateView }" :style="{ 'animation-delay': animationDelay }" class="content-container">
		<section id="map-panel" class="section-container">
			<div class="section-header clipped-medium-backward">
				<img src="/icons/deployable.svg" />
				<h1>Ubicaciones</h1>
			</div>
			<div class="section-content-container">
				<div class="map-marker-list">
					<button
						v-for="marker in markers"
						:key="marker.id"
						type="button"
						class="map-marker-item"
						:class="{ active: marker.id === selectedMarkerId }"
						@click="selectMarker(marker.id)">
						<span class="marker-dot" :style="{ backgroundColor: marker.color || defaultColor }"></span>
						<span class="marker-meta">
							<strong>{{ marker.label }}</strong>
							<small v-if="marker.subtitle">{{ marker.subtitle }}</small>
							<small class="marker-coords">X: {{ marker.x.toFixed(2) }}% // Y: {{ marker.y.toFixed(2) }}%</small>
						</span>
					</button>
				</div>
				<div class="map-help-box">
					<p class="help-title">COORDENADAS</p>
					<p class="help-coords">
						CURSOR:
						<span v-if="hoverCoords">X {{ hoverCoords.x }}% // Y {{ hoverCoords.y }}%</span>
						<span v-else>—</span>
					</p>
					<p class="help-hint">
						Edita <code>src/assets/info/map-config.json</code> para mover o agregar marcadores.
					</p>
				</div>
			</div>
		</section>

		<section id="map-display" class="section-container">
			<div class="section-header clipped-medium-backward">
				<img src="/icons/orbital.svg" />
				<h1>{{ mapTitle }}</h1>
			</div>
			<div class="section-content-container map-frame-wrapper">
				<div
					class="map-canvas"
					@mousemove="onMouseMove"
					@mouseleave="hoverCoords = null">
					<img :src="imagePath" :alt="mapTitle" class="map-image" />
					<div
						v-for="marker in markers"
						:key="marker.id"
						class="map-reticle"
						:class="{ active: marker.id === selectedMarkerId }"
						:style="{
							left: marker.x + '%',
							top: marker.y + '%',
							'--reticle-color': marker.color || defaultColor,
						}"
						@click="selectMarker(marker.id)">
						<svg class="reticle-svg" viewBox="0 0 120 120" aria-hidden="true">
							<circle
								class="ring-outer"
								cx="60"
								cy="60"
								r="46"
								fill="none"
								stroke-width="3"
								stroke-dasharray="22 14 8 14" />
							<circle
								class="ring-inner"
								cx="60"
								cy="60"
								r="30"
								fill="none"
								stroke-width="2.5"
								stroke-dasharray="14 10" />
							<circle
								class="ring-pulse"
								cx="60"
								cy="60"
								r="14"
								fill="none"
								stroke-width="2" />
							<circle class="ring-core" cx="60" cy="60" r="4.5" />
						</svg>
						<div class="reticle-label">
							<span class="label-name">{{ marker.label }}</span>
							<span v-if="marker.subtitle" class="label-sub">{{ marker.subtitle }}</span>
						</div>
					</div>
				</div>
			</div>
		</section>
	</div>
</template>

<script>
import MapConfig from "@/assets/info/map-config.json";

export default {
	name: "MapView",
	props: {
		animate: {
			type: Boolean,
			required: true,
		},
	},
	data() {
		return {
			animateView: this.animate,
			animationDelay: "0s",
			mapTitle: MapConfig.title,
			imagePath: MapConfig.imagePath,
			markers: MapConfig.markers || [],
			selectedMarkerId: MapConfig.activeMarkerId || (MapConfig.markers?.[0]?.id ?? ""),
			defaultColor: "#ff4242",
			hoverCoords: null,
		};
	},
	methods: {
		selectMarker(id) {
			this.selectedMarkerId = id;
		},
		onMouseMove(event) {
			const rect = event.currentTarget.getBoundingClientRect();
			if (!rect.width || !rect.height) return;
			const x = ((event.clientX - rect.left) / rect.width) * 100;
			const y = ((event.clientY - rect.top) / rect.height) * 100;
			this.hoverCoords = {
				x: Math.max(0, Math.min(100, x)).toFixed(2),
				y: Math.max(0, Math.min(100, y)).toFixed(2),
			};
		},
	},
};
</script>

<style scoped>
#mapView {
	display: flex;
	flex-direction: row;
	align-items: flex-start;
}

section#map-panel {
	width: 340px;
	margin: 50px 20px 50px 30px;
}

section#map-display {
	width: calc(100vw - 500px);
	max-width: 1380px;
	margin: 50px 30px 50px 10px;
}

.map-marker-list {
	display: flex;
	flex-direction: column;
	gap: 0.75rem;
	padding: 1rem;
}

.map-marker-item {
	display: flex;
	align-items: flex-start;
	gap: 0.75rem;
	width: 100%;
	padding: 0.75rem 0.9rem;
	border: 1px solid rgba(125, 187, 187, 0.35);
	background: rgba(12, 20, 22, 0.75);
	color: rgba(255, 255, 255, 0.87);
	text-align: left;
	cursor: pointer;
	transition: background-color 0.2s ease, border-color 0.2s ease;
	font-family: "Titillium Web", sans-serif;
}

.map-marker-item:hover {
	background: rgba(125, 187, 187, 0.16);
}

.map-marker-item.active {
	border-color: var(--primary-color);
	background: rgba(125, 187, 187, 0.22);
}

.marker-dot {
	width: 10px;
	height: 10px;
	border-radius: 50%;
	margin-top: 6px;
	flex-shrink: 0;
	box-shadow: 0 0 8px currentColor;
}

.marker-meta {
	display: flex;
	flex-direction: column;
	gap: 2px;
}

.marker-meta strong {
	font-family: "Big Shoulders Display", cursive;
	font-size: 20px;
	letter-spacing: 0.08em;
	text-transform: uppercase;
}

.marker-meta small {
	font-size: 12px;
	color: rgba(255, 255, 255, 0.67);
}

.marker-meta .marker-coords {
	font-family: "Inconsolata", monospace;
	color: var(--primary-color);
	margin-top: 2px;
}

.map-help-box {
	margin: 0 1rem 1rem;
	padding: 0.75rem 0.9rem;
	border-top: 1px solid rgba(125, 187, 187, 0.25);
	font-family: "Inconsolata", monospace;
	font-size: 12px;
	color: rgba(255, 255, 255, 0.72);
}

.help-title {
	margin: 0 0 0.25rem;
	font-weight: 700;
	color: var(--primary-color);
	letter-spacing: 0.1em;
}

.help-coords {
	margin: 0 0 0.5rem;
	color: rgba(255, 255, 255, 0.9);
}

.help-hint {
	margin: 0;
	line-height: 1.4;
}

.help-hint code {
	color: var(--primary-color);
}

.map-frame-wrapper {
	padding: 12px;
	display: flex;
	justify-content: center;
	align-items: center;
	background: rgba(12, 18, 20, 0.85);
}

.map-canvas {
	position: relative;
	display: inline-block;
	width: 100%;
	line-height: 0;
	overflow: hidden;
	border: 1px solid rgba(125, 187, 187, 0.45);
	cursor: crosshair;
}

.map-image {
	display: block;
	width: 100%;
	height: auto;
	user-select: none;
	-webkit-user-drag: none;
}

.map-reticle {
	position: absolute;
	transform: translate(-50%, -50%);
	width: 108px;
	height: 108px;
	pointer-events: auto;
	cursor: pointer;
	opacity: 0.75;
	transition: opacity 0.2s ease, transform 0.2s ease;
	z-index: 2;
}

.map-reticle.active {
	opacity: 1;
	z-index: 3;
}

.reticle-svg {
	width: 100%;
	height: 100%;
	filter: drop-shadow(0 0 6px var(--reticle-color));
}

.ring-outer {
	stroke: var(--reticle-color);
	transform-origin: 60px 60px;
	animation: reticle-spin-cw 12s linear infinite;
}

.ring-inner {
	stroke: var(--reticle-color);
	transform-origin: 60px 60px;
	animation: reticle-spin-ccw 7s linear infinite;
}

.ring-pulse {
	stroke: var(--reticle-color);
	transform-origin: 60px 60px;
	animation: reticle-pulse 2.2s ease-out infinite;
}

.ring-core {
	fill: var(--reticle-color);
}

.map-reticle:not(.active) .ring-outer {
	animation-duration: 24s;
}

.map-reticle:not(.active) .ring-inner {
	animation-duration: 14s;
}

.reticle-label {
	position: absolute;
	left: calc(100% + 4px);
	top: 50%;
	transform: translateY(-50%);
	background: rgba(12, 18, 20, 0.92);
	border-left: 3px solid var(--reticle-color);
	border-top: 1px solid rgba(255, 255, 255, 0.18);
	border-right: 1px solid rgba(255, 255, 255, 0.18);
	border-bottom: 1px solid rgba(255, 255, 255, 0.18);
	padding: 6px 10px;
	white-space: nowrap;
	line-height: 1.2;
	display: flex;
	flex-direction: column;
	gap: 2px;
	box-shadow: 0 4px 14px rgba(0, 0, 0, 0.55);
}

.label-name {
	font-family: "Big Shoulders Display", cursive;
	font-size: 20px;
	font-weight: 800;
	letter-spacing: 0.12em;
	color: #fff;
	text-transform: uppercase;
}

.label-sub {
	font-family: "Inconsolata", monospace;
	font-size: 11px;
	color: rgba(255, 255, 255, 0.78);
}

@keyframes reticle-spin-cw {
	from {
		transform: rotate(0deg);
	}
	to {
		transform: rotate(360deg);
	}
}

@keyframes reticle-spin-ccw {
	from {
		transform: rotate(360deg);
	}
	to {
		transform: rotate(0deg);
	}
}

@keyframes reticle-pulse {
	0% {
		transform: scale(0.75);
		opacity: 0.95;
	}
	100% {
		transform: scale(1.6);
		opacity: 0;
	}
}
</style>
