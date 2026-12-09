<script setup lang="ts">
import type { M3eDialogElement } from '@m3e/web/dialog';

const props = defineProps<{
	open: boolean;
}>();

const emit = defineEmits<{
	closed: [];
}>();

const dialog = useTemplateRef<M3eDialogElement>('dialog');

watch(
	() => props.open,
	(isOpen) => {
		if (isOpen) {
			dialog.value?.show();
		}
	},
);
</script>

<template>
	<!-- eslint-disable vue/no-deprecated-slot-attribute -->
	<m3e-dialog ref="dialog" dismissible @closed="emit('closed')">
		<span slot="header">Download Strontium Linux Home</span>
		<m3e-card>
			<m3e-action-list slot="content" variant="segmented">
				<m3e-list-action
					href="https://strontium-builds.ingstudios.dev/latest/strontium-home-x86_64.iso"
					target="_blank"
				>
					<Icon slot="leading" name="material-symbols:deployed-code-rounded" />
					Bootable ISO (.iso) x86_64
				</m3e-list-action>
				<m3e-list-action
					href="https://strontium-builds.ingstudios.dev/latest/strontium-home-x86_64.raw.xz"
					target="_blank"
				>
					<Icon slot="leading" name="material-symbols:archive-rounded" />
					Raw archive (.raw.xz) x86_64
				</m3e-list-action>
			</m3e-action-list>
		</m3e-card>
	</m3e-dialog>
</template>
