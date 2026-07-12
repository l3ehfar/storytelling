<script lang="ts">
  import { droppedItems } from '$lib/store';
  import { onMount } from 'svelte';
  import { writable, get } from 'svelte/store';
  import { faKeyboard, faPen } from '@fortawesome/free-solid-svg-icons';
  import { FontAwesomeIcon } from '@fortawesome/svelte-fontawesome';
  import { goto } from '$app/navigation';
  import { exportedHypotheses } from '$lib/store';
  import { notification } from '@marcellejs/core';

  let affinityDiagramArea;

  let isPanning = false;
  let panStartX = 0;
  let panStartY = 0;
  let panOffset = writable({ x: 0, y: 0 });

  function startPanning(event) {
    if (isSelecting) return;
    if (!isPanning && !isDragging && !isResizing) {
      isPanning = true;

      const rect = affinityDiagramArea.getBoundingClientRect();
      panStartX = event.clientX - rect.left;
      panStartY = event.clientY - rect.top;

      document.body.style.cursor = 'grabbing';
    }
  }

  function onPanMove(event) {
    if (isPanning) {
      const rect = affinityDiagramArea.getBoundingClientRect();
      const currentX = event.clientX - rect.left;
      const currentY = event.clientY - rect.top;

      const deltaX = currentX - panStartX;
      const deltaY = currentY - panStartY;

      panOffset.update((offset) => ({
        x: offset.x + deltaX,
        y: offset.y + deltaY,
      }));

      panStartX = currentX;
      panStartY = currentY;
    }
  }

  function stopPanning() {
    if (isPanning) {
      isPanning = false;
      document.body.style.cursor = 'auto';
    }
  }

  export const zoomLevel = writable(1);

  function zoomIn() {
    zoomLevel.update((level) => Math.min(level + 0.1));
  }

  function zoomOut() {
    zoomLevel.update((level) => Math.max(level - 0.1));
  }

  function resetZoom() {
    zoomLevel.set(1);
  }

  function handleWheel(event) {
    event.preventDefault();

    const currentZoom = get(zoomLevel);
    const zoomChange = event.deltaY > 0 ? -0.1 : 0.1;
    const newZoom = currentZoom + zoomChange;

    if (newZoom === currentZoom) return;

    const rect = affinityDiagramArea.getBoundingClientRect();

    const mouseXInDiagram = (event.clientX - rect.left - get(panOffset).x) / currentZoom;
    const mouseYInDiagram = (event.clientY - rect.top - get(panOffset).y) / currentZoom;

    panOffset.update((offset) => ({
      x: offset.x - mouseXInDiagram * (newZoom - currentZoom),
      y: offset.y - mouseYInDiagram * (newZoom - currentZoom),
    }));

    zoomLevel.set(newZoom);
  }

  let isSelectionMode = writable(false);
  let isSelecting = false;
  let selectionStart = { x: 0, y: 0 };
  let selectionBox = writable({ x: 0, y: 0, width: 0, height: 0 });
  let selectedItems = writable([]);
  export const rectangles = writable([]);

  export const nextId = writable(1);

  let isDragging = false;
  let draggedElement = null;
  let dragType = null;
  let startX = 0;
  let startY = 0;
  let initialX = 0;
  let initialY = 0;

  let initialItemPositions = [];

  let isResizing = false;
  let resizeStartX = 0;
  let resizeStartY = 0;
  let resizeStartWidth = 0;
  let resizeStartHeight = 0;
  let resizeStartLeft = 0;
  let resizeStartTop = 0;
  let resizeDirection = '';
  let resizingRectangle = null;

  function startResizing(event, rectangle, direction) {
    isResizing = true;
    resizeDirection = direction;
    resizingRectangle = rectangle;

    const zoom = get(zoomLevel);

    resizeStartX = event.clientX / zoom;
    resizeStartY = event.clientY / zoom;
    resizeStartWidth = rectangle.width;
    resizeStartHeight = rectangle.height;
    resizeStartLeft = rectangle.x;
    resizeStartTop = rectangle.y;

    document.addEventListener('pointermove', onResizeMove);
    document.addEventListener('pointerup', stopResizing);
  }

  function onResizeMove(event) {
    if (!isResizing || !resizingRectangle) return;

    const zoom = get(zoomLevel);

    let deltaX = event.clientX / zoom - resizeStartX;
    let deltaY = event.clientY / zoom - resizeStartY;

    rectangles.update((rects) => {
      return rects.map((rect) => {
        if (rect.id === resizingRectangle.id) {
          let newWidth = resizeStartWidth;
          let newHeight = resizeStartHeight;
          let newX = resizeStartLeft;
          let newY = resizeStartTop;

          if (resizeDirection.includes('right')) {
            newWidth = Math.max(20, resizeStartWidth + deltaX);
          }
          if (resizeDirection.includes('left')) {
            newWidth = Math.max(20, resizeStartWidth - deltaX);
            newX = resizeStartLeft + deltaX;
          }
          if (resizeDirection.includes('bottom')) {
            newHeight = Math.max(20, resizeStartHeight + deltaY);
          }
          if (resizeDirection.includes('top')) {
            newHeight = Math.max(20, resizeStartHeight - deltaY);
            newY = resizeStartTop + deltaY;
          }

          return {
            ...rect,
            x: newX,
            y: newY,
            width: newWidth,
            height: newHeight,
          };
        }
        return rect;
      });
    });
  }

  function stopResizing() {
    isResizing = false;
    resizingRectangle = null;
    document.removeEventListener('pointermove', onResizeMove);
    document.removeEventListener('pointerup', stopResizing);
  }
  function onDrop(event) {
    event.preventDefault();

    const droppedData = JSON.parse(event.dataTransfer.getData('text/plain'));
    const existingItem = get(droppedItems).find((item) => item.id === droppedData.id);

    const rect = affinityDiagramArea.getBoundingClientRect();
    const zoom = get(zoomLevel);
    const offset = get(panOffset);

    const x = (event.clientX - rect.left - offset.x) / zoom;
    const y = (event.clientY - rect.top - offset.y) / zoom;

    droppedItems.update((items) => {
      let newItems = [...items]; // Ensure immutability

      if (existingItem) {
        newItems = newItems.map((item) =>
          item.id === existingItem.id
            ? { ...item, x, y, parentId: null, rotation: Math.random() * 30 - 15 }
            : item,
        );
      } else {
        const newItem = {
          id: get(nextId),
          ...droppedData,
          x,
          y,
          parentId: null,
          rotation: Math.random() * 30 - 15,
        };

        newItems.push(newItem);
        nextId.update((n) => n + 1); // Increment next ID safely
      }

      return newItems;
    });
  }

  onMount(() => {
    affinityDiagramArea.addEventListener('dragover', (e) => e.preventDefault());
    affinityDiagramArea.addEventListener('drop', onDrop);

    document.addEventListener('pointermove', onPointerMove);
    document.addEventListener('pointerup', onPointerUp);

    return () => {
      document.removeEventListener('pointermove', onPointerMove);
      document.removeEventListener('pointerup', onPointerUp);
    };
  });

  function onPointerDown(event, element, type) {
    event.stopPropagation();
    event.preventDefault();
    isDragging = true;
    draggedElement = element;
    dragType = type;

    const rect = affinityDiagramArea.getBoundingClientRect();
    const zoom = get(zoomLevel);

    startX = (event.clientX - rect.left) / zoom;
    startY = (event.clientY - rect.top) / zoom;
    initialX = element.x;
    initialY = element.y;

    if (dragType === 'item') {
      droppedItems.update((items) => {
        const otherItems = items.filter((i) => i.id !== element.id);
        return [...otherItems, element];
      });
    } else if (dragType === 'rectangle') {
      rectangles.update((rects) => {
        const otherRects = rects.filter((r) => r.id !== element.id);
        return [...otherRects, element];
      });

      const currentItems = get(droppedItems).filter((item) =>
        element.items.some((i) => i.id === item.id),
      );

      initialItemPositions = currentItems.map((item) => ({
        id: item.id,
        x: item.x,
        y: item.y,
      }));
    }
  }

  function onPointerMove(event) {
    if (draggingTextBoxId !== null) {
      event.preventDefault();

      const zoom = get(zoomLevel);

      const currentX = (event.clientX - affinityDiagramArea.getBoundingClientRect().left) / zoom;
      const currentY = (event.clientY - affinityDiagramArea.getBoundingClientRect().top) / zoom;

      const deltaX = currentX - startX;
      const deltaY = currentY - startY;

      textBoxes.update((boxes) =>
        boxes.map((box) =>
          box.id === draggingTextBoxId
            ? { ...box, x: initialX + deltaX, y: initialY + deltaY }
            : box,
        ),
      );
    }
    if (isDragging && draggedElement) {
      event.preventDefault();
      const rect = affinityDiagramArea.getBoundingClientRect();
      const zoom = get(zoomLevel);

      const x = (event.clientX - rect.left) / zoom;
      const y = (event.clientY - rect.top) / zoom;

      const deltaX = x - startX;
      const deltaY = y - startY;

      if (dragType === 'item') {
        droppedItems.update((items) =>
          items.map((i) =>
            i.id === draggedElement.id ? { ...i, x: initialX + deltaX, y: initialY + deltaY } : i,
          ),
        );

        // Check rectangle membership updates
        updateRectangleMemberships(draggedElement.id);
      } else if (dragType === 'rectangle' && !isResizing) {
        rectangles.update((rects) =>
          rects.map((r) => {
            if (r.id === draggedElement.id) {
              const updatedRectangle = { ...r, x: initialX + deltaX, y: initialY + deltaY };

              const updatedItems = r.items.map((item) => {
                const initialItemPosition = initialItemPositions.find((pos) => pos.id === item.id);
                if (!initialItemPosition) return item;

                return {
                  ...item,
                  x: initialItemPosition.x + deltaX,
                  y: initialItemPosition.y + deltaY,
                };
              });

              droppedItems.update((items) =>
                items.map(
                  (item) => updatedItems.find((updatedItem) => updatedItem.id === item.id) || item,
                ),
              );

              return { ...updatedRectangle, items: updatedItems };
            }
            return r;
          }),
        );
      }
    }
  }

  function onPointerUp(event) {
    if (isDragging) {
      isDragging = false;
      draggedElement = null;
      dragType = null;
      initialItemPositions = [];
    }
    if (draggingTextBoxId !== null) {
      draggingTextBoxId = null; // Reset dragging state
    }
  }

  function removeItem(id) {
    droppedItems.update((items) => items.filter((item) => item.id !== id));

    rectangles.update((rects) =>
      rects.map((rectangle) => ({
        ...rectangle,
        items: rectangle.items.filter((item) => item.id !== id),
      })),
    );
  }

  function removeRectangle(id) {
    rectangles.update((rects) => rects.filter((rect) => rect.id !== id));
  }

  function toggleSelectionMode() {
    isSelectionMode.update((mode) => !mode);
  }

  function startSelection(event) {
    if (get(isSelectionMode)) {
      isSelecting = true;

      const rect = affinityDiagramArea.getBoundingClientRect();
      const zoom = get(zoomLevel);

      selectionStart = {
        x: (event.clientX - rect.left - get(panOffset).x) / zoom,
        y: (event.clientY - rect.top - get(panOffset).y) / zoom,
      };

      selectionBox.set({ x: selectionStart.x, y: selectionStart.y, width: 0, height: 0 });
      document.body.style.userSelect = 'none';
    }
  }

  function updateSelection(event) {
    if (isSelecting) {
      const rect = affinityDiagramArea.getBoundingClientRect();
      const zoom = get(zoomLevel);

      const x = (event.clientX - rect.left - get(panOffset).x) / zoom;
      const y = (event.clientY - rect.top - get(panOffset).y) / zoom;

      selectionBox.set({
        x: Math.min(x, selectionStart.x),
        y: Math.min(y, selectionStart.y),
        width: Math.abs(x - selectionStart.x),
        height: Math.abs(y - selectionStart.y),
      });

      highlightItemsInSelection();
    }
  }

  export let draggingTextBoxId = null; // Track the ID of the currently dragged text box

  function onTextBoxPointerDown(event, textBox) {
    if (event.target.tagName === 'TEXTAREA') return; // Let the textarea handle the event
    event.stopPropagation();
    event.preventDefault();

    const zoom = get(zoomLevel);

    startX = (event.clientX - affinityDiagramArea.getBoundingClientRect().left) / zoom;
    startY = (event.clientY - affinityDiagramArea.getBoundingClientRect().top) / zoom;
    initialX = textBox.x;
    initialY = textBox.y;

    draggingTextBoxId = textBox.id;
  }

  function endSelection() {
    if (isSelecting) {
      isSelecting = false;

      const { x, y, width, height } = get(selectionBox);
      const itemsInSelection = get(selectedItems);

      if (itemsInSelection.length > 0) {
        rectangles.update((rects) => {
          const newId = get(nextId); // ✅ Correctly get the next ID
          nextId.update((n) => n + 1); // ✅ Increment safely

          return [
            ...rects,
            {
              id: newId,
              x,
              y,
              width: 150 / zoom,
              height: 50 / zoom,
              items: [],
              text: '',
            },
          ];
        });
      }

      selectedItems.set([]);
      selectionBox.set({ x: 0, y: 0, width: 0, height: 0 });
      document.body.style.userSelect = 'auto';
    }
  }

  function createTextRectangle() {
    const zoom = get(zoomLevel);
    const offset = get(panOffset);

    const x = 100 / zoom - offset.x / zoom;
    const y = 100 / zoom - offset.y / zoom;

    rectangles.update((rects) => {
  const newId = get(nextId); // ✅ Correctly get the next ID
  nextId.update((n) => n + 1); // ✅ Increment safely

  return [
    ...rects,
    {
      id: newId,
      x,
      y,
      width: 150 / zoom,
      height: 50 / zoom,
      items: [],
      text: "",
    },
  ];
});
  }

  function highlightItemsInSelection() {
    const { x, y, width, height } = get(selectionBox);
    const selected = get(droppedItems).filter((item) => {
      return (
        item.x + (item.width || 90) >= x &&
        item.x <= x + width &&
        item.y + (item.height || 90) >= y &&
        item.y <= y + height
      );
    });
    selectedItems.set(selected);
  }

  function isItemSelected(item) {
    return get(selectedItems).some((selected) => selected.id === item.id);
  }

  function updateRectangleDimensions(rectangle) {
    return rectangle;
  }

  function isItemInsideRectangle(item, rectangle) {
    return !(
      item.x + (item.width || 90) < rectangle.x ||
      item.x > rectangle.x + rectangle.width ||
      item.y + (item.height || 90) < rectangle.y ||
      item.y > rectangle.y + rectangle.height
    );
  }

  function updateRectangleMemberships(itemId) {
    const item = get(droppedItems).find((i) => i.id === itemId);
    if (!item) return;

    rectangles.update((rects) => {
      return rects.map((rectangle) => {
        const isInside = isItemInsideRectangle(item, rectangle);
        const itemInRectangle = rectangle.items.some((i) => i.id === item.id);

        if (isInside && !itemInRectangle) {
          return { ...rectangle, items: [...rectangle.items, item] };
        } else if (!isInside && itemInRectangle) {
          return {
            ...rectangle,
            items: rectangle.items.filter((i) => i.id !== item.id),
          };
        }
        return rectangle;
      });
    });
  }

  function attachTextToRectangle(rectangleId) {
    const userText = prompt('Enter your hypothesis:');
    if (userText) {
      rectangles.update((rects) => {
        return rects.map((rect) => {
          if (rect.id === rectangleId) {
            return { ...rect, text: userText };
          }
          return rect;
        });
      });
    }
  }

  function updateRectangleText(rectangleId, newText) {
    rectangles.update((rects) =>
      rects.map((rect) => (rect.id === rectangleId ? { ...rect, text: newText } : rect)),
    );
  }

  function adjustHeight(event) {
    const element = event.target;
    element.style.height = 'auto';
    element.style.height = `${element.scrollHeight}px`;
  }

  // const exportMode = writable(false);
  // export let selectedOption = writable('1');

  // function toggleExportMode() {
  //   exportMode.update((mode) => {
  //     return !mode;
  //   });
  // }

  function resetAffinityDiagram() {
    rectangles.set([]);
    droppedItems.set([]);

    localStorage.removeItem('affinityDiagramRectangles');
    localStorage.removeItem('affinityDiagramDroppedItems');
  }

  function exportHypotheses() {
    const hypotheses = get(rectangles).map((rectangle) => ({
      id: rectangle.id,
      text: rectangle.text || '',
      items: rectangle.items.map((item) => ({
        id: item.id,
        type: item.type,
        src: item.src || null,
        caption: item.caption || null,
        text: item.text || null,
        x: item.x,
        y: item.y,
      })),
      x: rectangle.x,
      y: rectangle.y,
      width: rectangle.width,
      height: rectangle.height,
    }));

    if (!hypotheses.length) {
      notification({
        title: 'Export Failed',
        message: 'No hypotheses to export!',
        duration: 3000,
        type: 'danger',
      });
      return;
    }

    saveState();

    const hypothesesTexts = hypotheses
      .filter((rectangle) => rectangle.text?.trim() !== '') // Only export if text exists
      .map((rectangle) => ({
        id: rectangle.id,
        text: rectangle.text.trim(),
      }));

    // Save the hypotheses to the exportedHypotheses store
    exportedHypotheses.set(hypothesesTexts);

    console.log('Exported Hypotheses:', hypotheses);
    notification({
      title: 'Hypotheses Exported',
      message: 'Your hypotheses have been successfully submitted.',
      duration: 3000,
    });

    goto('/post-questionnaire');
  }

  const RECTANGLES_STORAGE_KEY = 'affinityDiagramRectangles';
  const DROPPED_ITEMS_STORAGE_KEY = 'affinityDiagramDroppedItems';

  function saveState() {
    localStorage.setItem('affinityDiagramRectangles', JSON.stringify(get(rectangles)));
    localStorage.setItem('affinityDiagramDroppedItems', JSON.stringify(get(droppedItems)));
  }

  export function resetData() {
    rectangles.set([]);
    droppedItems.set([]);

    localStorage.removeItem(RECTANGLES_STORAGE_KEY);
    localStorage.removeItem(DROPPED_ITEMS_STORAGE_KEY);

    console.log('Data has been reset for a new user.');
  }

  function loadState() {
    const savedRectangles = localStorage.getItem(RECTANGLES_STORAGE_KEY);
    const savedDroppedItems = localStorage.getItem(DROPPED_ITEMS_STORAGE_KEY);

    if (savedRectangles) {
      rectangles.set(JSON.parse(savedRectangles));
    }
    if (savedDroppedItems) {
      droppedItems.set(JSON.parse(savedDroppedItems));
    }
  }

  onMount(() => {
    const userId = localStorage.getItem('userId');

    if (userId) {
      const savedRectangles = localStorage.getItem('affinityDiagramRectangles');
      const savedDroppedItems = localStorage.getItem('affinityDiagramDroppedItems');

      if (savedRectangles) {
        rectangles.set(JSON.parse(savedRectangles));
      } else {
        rectangles.set([]);
      }

      if (savedDroppedItems) {
        droppedItems.set(JSON.parse(savedDroppedItems));
      } else {
        droppedItems.set([]);
      }
    } else {
      resetAffinityDiagram();
    }

    window.addEventListener('beforeunload', saveState);

    return () => {
      window.removeEventListener('beforeunload', saveState);
    };
  });

  export const textBoxes = writable([]);

  let nextTextBoxId = 1;

  function addTextBox() {
    const zoom = get(zoomLevel);
    const offset = get(panOffset);

    textBoxes.update((boxes) => [
      ...boxes,
      {
        id: nextTextBoxId++,
        x: 100 / zoom - offset.x / zoom,
        y: 100 / zoom - offset.y / zoom,
        text: '',
      },
    ]);
  }

  function updateTextBox(id, newText) {
    textBoxes.update((boxes) =>
      boxes.map((box) => (box.id === id ? { ...box, text: newText } : box)),
    );
  }

  function removeTextBox(id) {
    textBoxes.update((boxes) => boxes.filter((box) => box.id !== id));
  }
</script>

<div
  bind:this={affinityDiagramArea}
  class="affinity-diagram-area"
  class:rect-drawing={$isSelectionMode}
  on:pointerdown={(e) => {
    if (e.target.tagName !== 'TEXTAREA') {
      if (get(isSelectionMode)) {
        startSelection(e);
      } else {
        startPanning(e);
      }
    }
  }}
  on:pointermove={(e) => {
    if (isSelecting) {
      updateSelection(e);
    } else if (isPanning) {
      onPanMove(e);
    }
  }}
  on:pointerup={(e) => {
    if (isSelecting) {
      endSelection();
    }
    stopPanning();
  }}
  on:pointerleave={() => {
    if (isSelecting) {
      endSelection();
    }
    stopPanning();
  }}
  on:wheel={handleWheel}
>
  <div class="drop-area">
    <button on:click={addTextBox} class="btn btn-sm btn-secondary">
      <FontAwesomeIcon icon={faKeyboard} />
    </button>
    <div
      class="zoomable-content"
      style="
      transform: translate({$panOffset.x}px, {$panOffset.y}px) scale({$zoomLevel});
      transform-origin: 0 0;"
    >
      {#each $textBoxes as textBox (textBox.id)}
        <div
          class="text-box {draggingTextBoxId === textBox.id ? 'dragging' : ''}"
          style="
        position: absolute;
        left: {textBox.x}px;
        top: {textBox.y}px;
        background: rgba(255, 255, 255, 0.8);
        padding: 5px;
        border: 1px solid #ccc;
        border-radius: 4px;
        z-index: 5;
      "
          on:pointerdown={(e) => onTextBoxPointerDown(e, textBox)}
        >
          <textarea
            class="text-box-input"
            placeholder="Type something..."
            bind:value={textBox.text}
            on:input={(e) => {
              e.target.style.height = 'auto'; // Reset height
              e.target.style.height = `${e.target.scrollHeight}px`; // Adjust height
              updateTextBox(textBox.id, e.target.value); // Update store
            }}
            style="width: 100%; resize: none; overflow: hidden;"
          ></textarea>
          <button
            class="btn btn-xs absolute top-1 right-1"
            on:click={() => removeTextBox(textBox.id)}
            style="color:transparent"
          >
            ×
          </button>
        </div>
      {/each}

      {#each $droppedItems as item}
        <div
          class="dropped-item instax-style {isItemSelected(item) ? 'selected' : ''}"
          style="
          left: {item.x}px;
          top: {item.y}px;
          width: {item.width || 150}px;
          height: {item.height || 'auto'};
          transform: translate(-50%, -50%) rotate({item.rotation || 0}deg);
          position: absolute;
        "
          on:pointerdown={(e) => onPointerDown(e, item, 'item')}
        >
          <button
            class="btn btn-xs absolute top-1 right-1"
            on:click={() => removeItem(item.id)}
            style="color:transparent"
          >
            ×
          </button>
          {#if item.type === 'image-caption'}
            <img src={item.src} alt="Dropped Image" />
            <p>{item.caption}</p>
          {/if}
          {#if item.type === 'image'}
            <img src={item.src} alt="Dropped Image" />
          {/if}
          {#if item.type === 'caption'}
            <p>{item.text}</p>
          {/if}
        </div>
      {/each}

      {#if isSelecting}
        <div
          class="selection-box"
          style="
            left: {$selectionBox.x}px;
            top: {$selectionBox.y}px;
            width: {$selectionBox.width}px;
            height: {$selectionBox.height}px;
          "
        ></div>
      {/if}
    </div>
  </div>
</div>

<style>
  :global(body) {
    --box-shadow: 0px 1px 2px rgba(0, 0, 0, 0.1);
  }

  .text-box {
    min-width: 160px;
    min-height: 160px;
    box-shadow:
      2px 4px 6px rgba(0, 0, 0, 0.15),
      4px 8px 12px rgba(0, 0, 0, 0.1);
    background-color: rgb(254,254,156) !important;
    border-radius: 0px !important;
    border: none !important;
    padding: 10px !important;
    position: absolute;
    z-index: 5;
  }

  .text-box.dragging {
    cursor: grabbing;
    opacity: 0.8; /* Slight transparency during dragging */
  }

  .text-box-input {
    width: 100%;
    height: 100%;
    border: none;
    outline: none;
    background: transparent;
    font-size: 0.6rem;
    font-family: 'Comic Sans MS', 'Marker Felt', cursive;
    color: #444;
    resize: none;
    overflow: hidden;
  }

  .text-box-input:focus {
    outline: none; /* Remove focus outline */
  }
  .btn-xs {
    font-size: 0.7rem;
    padding: 2px 5px;
    background: none;
    border: none;
    cursor: pointer;
  }

  .btn-xs:hover {
    color: red;
  }

  .affinity-diagram-area.rect-drawing {
    cursor: crosshair;
  }

  .affinity-diagram-area {
    width: 100%;
    height: 100%;
    position: relative;
    display: flex;
    flex-direction: column;
    box-shadow: var(--box-shadow);
    overflow: auto;
    cursor: grab;
  }

  .affinity-diagram-area:active {
    cursor: grabbing;
  }

  .zoomable-content {
    position: absolute;
    transform-origin: 0 0;
    will-change: transform;
    top: 0;
    left: 0;
    z-index: 1;
  }

  .drop-area {
    flex: 1;
    position: relative;
    padding: 10px;
    border: 1px dashed #e6e6e6;
    border-radius: 8px;
    background-color: #fff;
    box-shadow: var(--box-shadow);
    overflow: scroll;
  }

  .dropped-item {
    display: flex;
    min-height: 186px;
    flex-direction: column;
    align-items: center;
    justify-content: flex-start;
    padding: 7px;
    background-color: #fff;
    border: 1px solid #e6e6e6;
    border-radius: 8px;
    cursor: grab;
    position: absolute;
    user-select: none;
    touch-action: none;
    z-index: 1;
    box-shadow: 0px 1px 1px rgba(0, 0, 0, 0.4);
    transform-origin: center; /* Ensure rotation happens around the center */
  }

  .dropped-item:active {
    cursor: grabbing;
  }

  .dropped-item img {
    width: 100%;
    height: auto;
    margin-bottom: 3px;
  }

  .dropped-item p {
    font-size: 0.5rem;
    position: relative;
    color: #444;
    text-align: center;
    margin: 0;
    padding: 1px;
    font-family: 'Roboto Mono', monospace;
  }

  .btn-circle {
    font-size: 0.8rem;
  }

  .absolute {
    position: absolute;
  }

  .top-1 {
    top: -0.5rem;
  }

  .right-1 {
    right: -0.5rem;
  }

  .bottom-1 {
    bottom: -0.5rem;
  }

  .left-1 {
    left: -0.5rem;
  }

  .selection-box {
    position: absolute;
    border: 2px dashed blue;
    background-color: rgba(173, 216, 230, 0.3);
    cursor: grab;
    touch-action: none;
    z-index: 0;
  }

  .selection-box:active {
    cursor: grabbing;
  }

  .selected {
    border: 2px solid blue;
  }

  .btn {
    position: absolute; /* Ensure it can layer above other content */
    z-index: 1000;
  }
</style>
