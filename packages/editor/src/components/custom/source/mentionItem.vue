<template>
	<node-view-wrapper
		v-if="node"
		as="span"
		class="power-editor-mention-container"
		:class="[
			{
				dark: thisTheme === 'dark',
				selected: selected,
				showing: showPopper && thisMentionList.length > 0,
				'tracked-change': !!node.attrs.trackedChange,
			},
			node.attrs.trackedChange
				? `tracked-change-${node.attrs.trackedChange.type}`
				: '',
		]"
		:style="{
			'--selected-bg': focusForeground,
			'--selected-bg-hover': hoverForeground,
			'--selected-bg-active': activeForeground,
		}"
	>
		<Teleport to="body">
			<transition name="power-editor-mention-popper-fade">
				<div
					v-show="showPopper && thisMentionList.length > 0"
					ref="popper"
					class="power-editor-mention-popper-container"
					:class="{ dark: thisTheme === 'dark' }"
					:style="{
						left: `${left}px`,
						top: `${top}px`,
						visibility: positionReady ? 'visible' : 'hidden',
					}"
				>
					<div
						v-show="isLoading()"
						class="power-editor-mention-popper-list-loading-block"
					>
						<fv-progressRing
							loading="true"
							r="10"
							borderWidth="2"
							:color="thisForeground"
							:background="
								thisTheme === 'dark'
									? 'rgba(0, 0, 0, 0.3)'
									: 'rgba(200, 200, 200, 0.3)'
							"
						></fv-progressRing>
					</div>
					<fv-list-view
						:modelValue="thisMentionList"
						:theme="thisTheme"
						class="power-editor-mention-popper-list-view"
						ref="list"
						itemBorderRadius="6"
						:itemBorderWidth="1"
						:itemBorderColor="'rgba(120, 120, 120, 0.1)'"
						:rowHeight="30"
						@chooseItem="chooseItem"
					>
						<template v-slot:listItem="x">
							<img
								v-if="x.item.image"
								class="power-editor-mention-img"
								:class="[
									{ avatar: valueTrigger(x.item.avatarImg) },
								]"
								:src="x.valueTrigger(x.item.image)"
								alt=""
								:style="{
									width: `${x.item.imageWidth || 'auto'}`,
								}"
							/>
							<i
								v-if="x.item.icon"
								class="ms-Icon"
								:class="[`ms-Icon--${x.valueTrigger(x.item.icon)}`]"
								:style="{ color: x.valueTrigger(x.item.iconColor) }"
								style="margin-right: 15px"
							></i>
							<p
								:style="{
									color:
										x.valueTrigger(x.item.type) == 'header'
											? thisForeground
											: x.item.color,
								}"
								style="flex: 1; font-size: 12px"
							>
								{{ x.valueTrigger(x.item.name) }}
							</p>
						</template>
					</fv-list-view>
				</div>
			</transition>
		</Teleport>
		<span
			class="power-editor-mention-display-block"
			@click="
				editor.storage.defaultStorage.mentionItemTools.mentionClickCallback(
					node.attrs.currentItem,
					node.attrs.value,
				)
			"
		>
			<p
				v-if="
					!node.attrs.currentItem.image &&
					!node.attrs.currentItem.icon
				"
				class="power-editor-mention-icon"
			>
				<i class="ms-Icon ms-Icon--Accounts"></i>
			</p>
			<img
				v-if="node.attrs.currentItem.image"
				:src="valueTrigger(node.attrs.currentItem.image)"
				alt=""
				class="power-editor-mention-rendered-img"
				:class="[
					{ avatar: valueTrigger(node.attrs.currentItem.avatarImg) },
				]"
				style="height: 15px"
			/>
			<i
				v-if="node.attrs.currentItem.icon"
				class="ms-Icon power-editor-mention-icon"
				:class="[
					`ms-Icon--${valueTrigger(node.attrs.currentItem.icon)}`,
				]"
				:style="{
					color: valueTrigger(node.attrs.currentItem.iconColor),
				}"
			></i>
			<input
				v-show="!node.attrs.freeze"
				v-model="node.attrs.value"
				class="power-editor-mention-input"
				:placeholder="thisPlaceholder"
				:class="[{ freeze: node.attrs.freeze }]"
				:readonly="node.attrs.freeze"
				ref="target"
				:title="node.attrs.value"
				:style="{ color: node.attrs.currentItem.color }"
				@keydown.backspace="delRecover"
				@keydown.tab="skipNode"
				@keydown="closeWithLeftRight($event)"
			/>
			<p
				:title="node.attrs.value"
				class="power-editor-mention-placeholder"
				:class="[{ show: node.attrs.freeze }]"
				:style="{ color: node.attrs.currentItem.color }"
			>
				{{ node.attrs.value ? node.attrs.value : thisPlaceholder }}
			</p>
		</span>
	</node-view-wrapper>
</template>

<script>
import { NodeViewWrapper } from "@tiptap/vue-3";
import onecolor from "onecolor";
import { TextSelection } from "@tiptap/pm/state";

import {
	autoUpdate,
	computePosition,
	flip,
	offset,
	shift,
} from "@floating-ui/dom";

export default {
	components: {
		NodeViewWrapper,
	},
	props: {
		// the editor instance
		editor: {
			type: Object,
		},

		// the current node
		node: {
			type: Object,
		},

		// an array of decorations
		decorations: {
			type: Array,
		},

		// `true` when there is a `NodeSelection` at the current node view
		selected: {
			type: Boolean,
		},

		// access to the node extension, for example to get options
		extension: {
			type: Object,
		},

		// get the document position of the current node
		getPos: {
			type: Function,
		},

		// update attributes of the current node
		updateAttributes: {
			type: Function,
		},

		// delete the current node
		deleteNode: {
			type: Function,
		},
	},
	data() {
		return {
			left: 0,
			top: 0,
			positionReady: false,
			positionCleanup: null,
			positionUpdateId: 0,
			showPopper: false,
			outsideEvent: (event) => {
				if (!this.showPopper) return 0;
				const isInside = (root) => {
					if (!root || !event.target) return false;
					if (event.composedPath) {
						const path = event.composedPath();
						if (path.includes(root)) return true;
					}
					let x = event.target;
					while (x && x.tagName && x.tagName.toLowerCase() != "body") {
						if (x === root) return true;
						x = x.parentNode;
					}
					return false;
				};
				if (!isInside(this.$el) && !isInside(this.$refs.popper)) this.close();
			},
			thisTheme: this.editor.storage.defaultStorage.theme,
			thisForeground:
				this.editor.storage.defaultStorage.mentionItemTools.headerForeground(),
		};
	},
	watch: {
		thisPlaceholder(val) {
			if (val !== this.node.attrs.placeholder) {
				this.updateAttributes({
					placeholder: val,
				});
			}
		},
		showPopper(val) {
			if (!val) {
				this.stopPositionAutoUpdate();
				this.positionReady = false;
				return;
			}
			this.$nextTick(() => {
				this.startPositionAutoUpdate();
			});
		},
		thisMentionList(newList) {
			if (!this.showPopper || !newList.length) return;
			this.$nextTick(() => {
				this.updatePosition();
			});
		},
		"node.attrs.value"(newVal, oldVal) {
			this.delRecover();
			this.getFilterItems(newVal, oldVal);
		},
		"editor.storage.defaultStorage.theme"(val) {
			this.thisTheme = val;
		},
		"editor.storage.defaultStorage.mentionItemTools.headerForeground"() {
			this.thisForeground =
				this.editor.storage.defaultStorage.mentionItemTools.headerForeground();
		},
	},
	computed: {
		focusForeground() {
			try {
				let color = onecolor(this.thisForeground);
				color = color.alpha(0.2);
				return color.cssa();
			} catch (e) {
				return "";
			}
		},
		hoverForeground() {
			try {
				let color = onecolor(this.thisForeground);
				color = color.alpha(0.3);
				return color.cssa();
			} catch (e) {
				return "";
			}
		},
		activeForeground() {
			try {
				let color = onecolor(this.thisForeground);
				color = color.alpha(0.4);
				return color.cssa();
			} catch (e) {
				return "";
			}
		},
		thisPlaceholder() {
			const placeholder =
				this.editor.storage.defaultStorage.mentionItemTools?.placeholder?.(
					this.node.attrs.currentItem,
					this.node.attrs.value,
				);

			return placeholder || this.node.attrs.placeholder;
		},
		thisMentionList() {
			return (
				this.editor.storage.defaultStorage?.mentionItemTools?.mentionList() ||
				[]
			);
		},
	},
	mounted() {
		this.outSideClickInit();
		if (this.thisPlaceholder !== this.node.attrs.placeholder) {
            // 其实大可放弃note.attrs.placeholder，因为placeholder是根据currentItem和value计算的
            // 这里不使用$nextTick的话, mounted() 里立刻 updateAttributes()，触发了 NodeView 重排；这时 TipTap 还在给旧 NodeView 发 selectionUpdate，旧实例里的 getPos() 就炸了。
			this.$nextTick(() => {
				this.updateAttributes({
					placeholder: this.thisPlaceholder,
				});
			});
		}
		setTimeout(() => {
			if (!this.node.attrs.freeze) {
				this.show();
				this.$refs.target.focus();
				this.$refs.list.setFocus();
			}
		}, 300);
		this.getFilterItems(this.node.attrs.value, "");
	},

	methods: {
		outSideClickInit() {
			window.addEventListener("click", this.outsideEvent);
		},
		startPositionAutoUpdate() {
			this.stopPositionAutoUpdate();
			const reference = this.$refs.target;
			const floating = this.$refs.popper;
			if (!reference || !floating) return;
			this.positionReady = false;
			this.positionCleanup = autoUpdate(reference, floating, this.updatePosition, {
				ancestorScroll: true,
				ancestorResize: true,
				elementResize: true,
			});
		},
		stopPositionAutoUpdate() {
			this.positionUpdateId += 1;
			if (this.positionCleanup) {
				this.positionCleanup();
				this.positionCleanup = null;
			}
		},
		async updatePosition() {
			const reference = this.$refs.target;
			const floating = this.$refs.popper;
			if (!reference || !floating) return;
			const updateId = ++this.positionUpdateId;
			const { x, y } = await computePosition(reference, floating, {
				strategy: "fixed",
				placement: "bottom-start",
				middleware: [
					offset({ mainAxis: 6, crossAxis: -20 }),
					flip({ padding: 12 }),
					shift({ padding: 12 }),
				],
			});
			if (updateId !== this.positionUpdateId || reference !== this.$refs.target || floating !== this.$refs.popper) return;
			this.left = x;
			this.top = y;
			this.positionReady = true;
		},
		show() {
			if (!this.editor.isEditable) return;
			this.showPopper = true;
			setTimeout(() => {
				this.$refs.target.focus();
			}, 300);
		},
		async getFilterItems(newVal, oldVal) {
			await this.editor.storage.defaultStorage.mentionItemTools.filterFunc(
				newVal,
				oldVal,
			);
		},
		chooseItem(event) {
			this.updateAttributes({
				value: event.item.name,
				currentItem: event.item,
				freeze: true,
			});
			this.editor.storage.defaultStorage.mentionItemTools.chooseItemCallback(
				event.item,
				this.node.attrs.value,
			);
			this.close();
		},
		isLoading() {
			return (
				this.editor.storage.defaultStorage.mentionItemTools?.isLoading() ||
				false
			);
		},
		valueTrigger(val) {
			if (typeof val === "function") return val();
			return val;
		},
		delRecover() {
			if (this.node.attrs.value === "") {
				this.deleteNode();
				this.editor.commands.focus();
				this.editor.commands.insertContent("@");
			}
		},
		skipNode(event) {
			event.preventDefault();
			this.editor.commands.focus();
		},
		close() {
			this.showPopper = false;
			this.$refs.list.setBlur();
			this.editor.commands.focus();
		},
		closeWithoutSelection() {
			this.close();
			const { tr } = this.editor.view.state;
			let selection = null;
			if (this.$refs.target.selectionEnd === 0)
				selection = TextSelection.near(tr.doc.resolve(this.getPos()));
			else
				selection = TextSelection.near(
					tr.doc.resolve(this.getPos() + this.node.nodeSize - 1),
				);
			tr.setSelection(selection);
			this.editor.view.dispatch(tr);
			this.updateAttributes({
				freeze: true,
			});
		},
		closeWithLeftRight(event) {
			if (!this.$refs.target) return;
			let startPos = this.$refs.target.selectionStart;
			let endPos = this.$refs.target.selectionEnd;
			if (startPos !== endPos) {
				return;
			}
			if (event.key === "ArrowLeft") {
				if (startPos === 0) {
					this.closeWithoutSelection();
				}
			}
			if (event.key === "ArrowRight") {
				if (startPos === this.$refs.target.value.length) {
					this.closeWithoutSelection();
				}
			}
		},
	},
	beforeUnmount() {
		this.stopPositionAutoUpdate();
		window.removeEventListener("click", this.outsideEvent);
	},
};
</script>

<style lang="scss">
.power-editor-mention-container {
	position: relative;
	width: auto;
	height: auto;
	padding: 0px 3px 0px 3px;
	background: rgba(250, 250, 250, 1);
	font-size: 16px;
	border-radius: 6px;
	transition: background-color 0.3s;
	box-sizing: border-box;
	display: inline-flex;
	align-items: center;
	cursor: pointer;

	--selected-bg: rgba(45, 170, 219, 0.2);
	--selected-bg-hover: rgba(45, 170, 219, 0.3);
	--selected-bg-active: rgba(45, 170, 219, 0.4);

	&.showing {
		z-index: 3;
	}

	&.selected {
		background: var(--selected-bg, rgba(45, 170, 219, 0.2));
	}

	&:hover {
		background: var(--selected-bg-hover);
		box-shadow: 0px 0px 3px rgba(0, 0, 0, 0.05);
	}

	&:active {
		background: var(--selected-bg-active);
	}

	&.dark {
		background: rgba(36, 36, 36, 1);

		&.selected {
			background: var(--selected-bg, rgba(45, 170, 219, 0.2));
		}

		&:hover {
			background: rgba(75, 75, 75, 0.6);
		}

		.power-editor-mention-display-block {
			.power-editor-mention-icon {
				color: whitesmoke;
			}

			.power-editor-mention-input {
				background: transparent;
				color: whitesmoke;
			}
		}
	}

	.power-editor-mention-display-block {
		position: relative;
		width: auto;
		max-width: 320px;
		height: 100%;
		font-size: 16px;
		box-sizing: border-box;
		display: inline-flex;
		align-items: center;
		overflow: hidden;

		.power-editor-mention-icon {
			width: 20px;
			height: 20px;
			margin: 0px 2px 0px 3px;
			font-size: 13px;
			text-align: center;
			object-fit: contain;
			display: inline-flex;
			align-items: center;
			overflow: hidden;
		}

		.power-editor-mention-rendered-img {
			width: 20px;
			height: 20px;
			margin: 0px 2px 0px 3px;
			font-size: 13px;
			text-align: center;
			object-fit: contain;
			display: inline-block;
			overflow: hidden;

			&.avatar {
				max-width: 15px;
				border-radius: 50%;
			}
		}

		.power-editor-mention-input {
			position: absolute;
			left: 23px;
			width: calc(100% - 23px);
			height: 100%;
			padding: 0px;
			padding-right: 0px;
			background: transparent;
			font-size: 0.8rem;
			font-weight: bold;
			border: none;
			box-sizing: border-box;
			outline: none;
			user-select: all;

			&.freeze {
				cursor: pointer;
			}
		}

		.power-editor-mention-placeholder {
			position: relative;
			min-width: 20px;
			width: auto;
			height: 100%;
			margin: 0px;
			background: transparent;
			font-size: 0.81rem;
			font-weight: bold;
			border: none;
			white-space: nowrap;
			text-overflow: ellipsis;
			opacity: 0;
			user-select: none;
			overflow: hidden;
			z-index: -1;

			&.show {
				opacity: 1;
				z-index: 1;
			}
		}
	}

}
	.power-editor-mention-popper-container {
		position: fixed;
		left: 0px;
		top: 100%;
		width: 280px;
		height: 360px;
		background: rgba(255, 255, 255, 1);
		&.dark {
			background: rgba(56, 56, 56, 1);
		}

		border: rgba(50, 49, 48, 0.1) solid thin;
		border-radius: 12px;
		box-sizing: border-box;
		display: flex;
		align-items: center;
		flex-direction: column;
		box-shadow: 0px 0px 1px rgba(0, 0, 0, 0.1);
		z-index: 10000;

		.power-editor-mention-popper-list-loading-block {
			position: absolute;
			width: 100%;
			height: 35px;
			display: flex;
			align-items: center;
			justify-content: center;
		}

		.power-editor-mention-popper-list-view {
			position: relative;
			width: 100%;
			height: 100%;
			flex: 1;
			border-radius: 6px;

			.power-editor-mention-img {
				width: auto;
				height: 20px;
				max-height: 20px;
				margin-right: 15px;
				object-fit: contain;

				&.avatar {
					width: 30px;
					max-width: 30px;
					border-radius: 50%;
				}
			}
		}
	}

	.power-editor-mention-popper-fade-enter-active {
		transition:
			opacity 0.1s ease-out,
			transform 0.1s ease-out;
		transform-origin: 50% 0%;
	}

	.power-editor-mention-popper-fade-enter-from {
		transform: scale(0);
		opacity: 0;
	}

	.power-editor-mention-popper-fade-enter-to {
		transform: scale(1);
		opacity: 1;
	}

	.power-editor-mention-popper-fade-leave-active {
		transition: transform 0.01s ease-out;
		transform-origin: 50% 0%;
	}

	.power-editor-mention-popper-fade-leave-from {
		transform: scale(1);
	}

	.power-editor-mention-popper-fade-leave-to {
		transform: scale(0);
	}
</style>
