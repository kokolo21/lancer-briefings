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
						@click="focusMarker(marker)">
						<span class="marker-dot" :style="{ backgroundColor: marker.color || defaultColor }"></span>
						<span class="marker-meta">
							<strong>{{ marker.label }}</strong>
							<small v-if="marker.subtitle">{{ marker.subtitle }}</small>
							<small class="marker-coords">X: {{ marker.x.toFixed(2) }}% // Y: {{ marker.y.toFixed(2) }}%</small>
						</span>
					</button>
				</div>
				<div class="map-help-box">
					<p class="help-title">CONTROLES</p>
					<p class="help-coords">
						ZOOM: <span>{{ Math.round(zoom * 100) }}%</span>
					</p>
					<p class="help-coords">
						CURSOR:
						<span v-if="hoverCoords">X {{ hoverCoords.x }}% // Y {{ hoverCoords.y }}%</span>
						<span v-else>—</span>
					</p>
					<p class="help-hint">
						Rueda del mouse para zoom, arrastra para mover. Edita <code>src/assets/info/map-config.json</code> para mover o agregar marcadores.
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
				<div class="map-controls">
					<button type="button" class="map-ctrl-btn" title="Acercar" @click="zoomBy(1.25)">+</button>
					<span class="map-zoom-readout">{{ Math.round(zoom * 100) }}%</span>
					<button type="button" class="map-ctrl-btn" title="Alejar" @click="zoomBy(0.8)">−</button>
					<button type="button" class="map-ctrl-btn reset-btn" title="Restablecer vista" @click="resetView">
						Restablecer
					</button>
				</div>

				<div
					ref="viewport"
					class="map-viewport"
					:class="{ dragging: isDragging }"
					@wheel.prevent="onWheel"
					@pointerdown="onPointerDown"
					@pointermove="onPointerMove"
					@pointerup="onPointerUp"
					@pointercancel="onPointerUp"
					@mouseleave="hoverCoords = null">
					<div
						ref="canvas"
						class="map-canvas"
						:class="{ transitioning: isTransitioning }"
						:style="canvasStyle">
						<img
							:src="imagePath"
							:alt="mapTitle"
							class="map-image"
							draggable="false"
							@load="clampPan" />
						<div
							v-for="marker in markers"
							:key="marker.id"
							class="map-reticle"
							:class="{ active: marker.id === selectedMarkerId }"
							:style="{
								left: marker.x + '%',
								top: marker.y + '%',
								'--reticle-color': marker.color || defaultColor,
								'--reticle-scale': 1 / zoom,
							}"
							@click.stop="selectMarker(marker.id)">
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
			</div>
		</section>
	</div>
</template>

<script>
import MapConfig from "@/assets/info/map-config.json";

const MIN_ZOOM = 1;
const MAX_ZOOM = 5;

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
			zoom: 1,
			panX: 0,
			panY: 0,
			isDragging: false,
			isTransitioning: false,
			dragStartX: 0,
			dragStartY: 0,
			panStartX: 0,
			panStartY: 0,
			transitionTimer: null,
		};
	},
	computed: {
		canvasStyle() {
			return {
				transform: `translate(${this.panX}px, ${this.panY}px) scale(${this.zoom})`,
			};
		},
	},
	mounted() {
		window.addEventListener("resize", this.clampPan);
	},
	beforeUnmount() {
		window.removeEventListener("resize", this.clampPan);
		if (this.transitionTimer) clearTimeout(this.transitionTimer);
	},
	methods: {
		selectMarker(id) {
			this.selectedMarkerId = id;
		},
		withTransition() {
			this.isTransitioning = true;
			if (this.transitionTimer) clearTimeout(this.transitionTimer);
			this.transitionTimer = setTimeout(() => {
				this.isTransitioning = false;
			}, 260);
		},
		clampPan() {
			const viewport = this.$refs.viewport;
			if (!viewport) return;
			const vw = viewport.clientWidth;
			const vh = viewport.clientHeight;
			const scaledW = vw * this.zoom;
			const scaledH = vh * this.zoom;
			const minX = Math.min(0, vw - scaledW);
			const minY = Math.min(0, vh - scaledH);
			this.panX = Math.max(minX, Math.min(0, this.panX));
			this.panY = Math.max(minY, Math.min(0, this.panY));
		},
		setZoomAt(newZoom, originX, originY) {
			const clamped = Math.max(MIN_ZOOM, Math.min(MAX_ZOOM, newZoom));
			if (clamped === this.zoom) return;
			const ratio = clamped / this.zoom;
			this.panX = originX - (originX - this.panX) * ratio;
			this.panY = originY - (originY - this.panY) * ratio;
			this.zoom = clamped;
			this.clampPan();
		},
		zoomBy(factor) {
			const viewport = this.$refs.viewport;
			if (!viewport) return;
			this.withTransition();
			this.setZoomAt(
				this.zoom * factor,
				viewport.clientWidth / 2,
				viewport.clientHeight / 2
			);
		},
		resetView() {
			this.withTransition();
			this.zoom = 1;
			this.panX = 0;
			this.panY = 0;
		},
		focusMarker(marker) {
			this.selectedMarkerId = marker.id;
			const viewport = this.$refs.viewport;
			if (!viewport) return;
			const targetZoom = Math.max(this.zoom, 2);
			const vw = viewport.clientWidth;
			const vh = viewport.clientHeight;
			this.withTransition();
			this.zoom = Math.min(MAX_ZOOM, targetZoom);
			const mx = (marker.x / 100) * vw;
			const my = (marker.y / 100) * vh;
			this.panX = vw / 2 - mx * this.zoom;
			this.panY = vh / 2 - my * this.zoom;
			this.clampPan();
		},
		onWheel(event) {
			const viewport = this.$refs.viewport;
			if (!viewport) return;
			this.isTransitioning = false;
			const rect = viewport.getBoundingClientRect();
			const originX = event.clientX - rect.left;
			const originY = event.clientY - rect.top;
			const factor = event.deltaY < 0 ? 1.15 : 0.87;
			this.setZoomAt(this.zoom * factor, originX, originY);
			this.updateHoverCoords(event);
		},
		onPointerDown(event) {
			if (event.button !== 0) return;
			if (event.target.closest(".map-reticle")) return;
			this.isDragging = true;
			this.isTransitioning = false;
			this.dragStartX = event.clientX;
			this.dragStartY = event.clientY;
			this.panStartX = this.panX;
			this.panStartY = this.panY;
			event.currentTarget.setPointerCapture(event.pointerId);
		},
		onPointerMove(event) {
			if (this.isDragging) {
				this.panX = this.panStartX + (event.clientX - this.dragStartX);
				this.panY = this.panStartY + (event.clientY - this.dragStartY);
				this.clampPan();
			}
			this.updateHoverCoords(event);
		},
		onPointerUp(event) {
			if (!this.isDragging) return;
			this.isDragging = false;
			if (event.currentTarget.hasPointerCapture?.(event.pointerId)) {
				event.currentTarget.releasePointerCapture(event.pointerId);
			}
		},
		updateHoverCoords(event) {
			const canvas = this.$refs.canvas;
			if (!canvas) return;
			const rect = canvas.getBoundingClientRect();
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
	margin: 0 0 0.35rem;
	color: rgba(255, 255, 255, 0.9);
}

.help-hint {
	margin: 0.25rem 0 0;
	line-height: 1.4;
}

.help-hint code {
	color: var(--primary-color);
}

.map-frame-wrapper {
	position: relative;
	padding: 12px;
	display: flex;
	flex-direction: column;
	gap: 10px;
	background: rgba(12, 18, 20, 0.85);
}

.map-controls {
	display: flex;
	align-items: center;
	justify-content: flex-end;
	gap: 6px;
}

.map-ctrl-btn {
	min-width: 34px;
	height: 30px;
	padding: 0 10px;
	border: 1px solid rgba(125, 187, 187, 0.5);
	background: rgba(12, 20, 22, 0.9);
	color: #fff;
	font-family: "Inconsolata", monospace;
	font-size: 14px;
	font-weight: 700;
	cursor: pointer;
	transition: background-color 0.15s ease, border-color 0.15s ease;
}

.map-ctrl-btn:hover {
	background: rgba(125, 187, 187, 0.25);
	border-color: var(--primary-color);
}

.map-ctrl-btn.reset-btn {
	text-transform: uppercase;
	font-size: 12px;
	letter-spacing: 0.08em;
}

.map-zoom-readout {
	min-width: 54px;
	text-align: center;
	font-family: "Inconsolata", monospace;
	font-size: 13px;
	color: var(--primary-color);
}

.map-viewport {
	position: relative;
	width: 100%;
	overflow: hidden;
	border: 1px solid rgba(125, 187, 187, 0.45);
	background: #0a1012;
	cursor: grab;
	touch-action: none;
	user-select: none;
}

.map-viewport.dragging {
	cursor: grabbing;
}

.map-canvas {
	position: relative;
	display: block;
	width: 100%;
	line-height: 0;
	transform-origin: 0 0;
	will-change: transform;
}

.map-canvas.transitioning {
	transition: transform 0.25s ease-out;
}

.map-image {
	display: block;
	width: 100%;
	height: auto;
	user-select: none;
	-webkit-user-drag: none;
	pointer-events: none;
}

.map-reticle {
	position: absolute;
	transform: translate(-50%, -50%) scale(var(--reticle-scale, 1));
	width: 108px;
	height: 108px;
	pointer-events: auto;
	cursor: pointer;
	opacity: 0.75;
	transition: opacity 0.2s ease;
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
