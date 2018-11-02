Delete, Done/Pending state change  (component transition)
  1. add fade <transition> to button in `TheList.vue`, add styles
  2. made fade a reusable component (create `FadeTransition.vue`), use component for button and text in `TheList.vue`
  3. could just add <transition> to `TodoItem.vue`, but lets add <transition-group> to list, add styles

Detail view/list view (route based dynamic transition)
  4. add fade component to add button in `App.vue`
  5. add <transition> to `App.vue` wrapping <router-view>
  6. add watch to control flow of state, add keyframes
	6.5. `.inner` to position: absolute, width: 100% to get rid of jerkiness

Validation (animation - keyframe)
  7. add fade component to error text and buttons in `TheItem.vue`
  8. add error class to button, add keyframes


Load app (svg)
  9. add load conditional based on `loading` value
  10. add loading svg and look at GSAP


Additional challenge: Transition/animate check mark/done.
Additional challenge: Make delete item a different transition than the item leave transition
Additional challenge: Add a sense of urgency to past-due items, or items nearing due date.

