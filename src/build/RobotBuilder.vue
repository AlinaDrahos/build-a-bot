<template>
  <div class="content">
    <div class="preview">
      <div class="preview-content">
        <div class="top-row">
          <img :src="selectedRobot.head.imageUrl" alt="selected Head"/>
        </div>
        <div class="middle-row">
          <img :src="selectedRobot.leftArm.imageUrl" class="rotate-left" alt="selected Left Arm"/>
          <img :src="selectedRobot.torso.imageUrl" alt="selected Torso"/>
          <img :src="selectedRobot.rightArm.imageUrl" class="rotate-right"
              alt="selected Right Arm"/>
        </div>
        <div class="bottom-row">
          <img :src="selectedRobot.base.imageUrl" alt="selected Base"/>
        </div>
      </div>
  <button class="add-to-cart" @click="addToCart()">Add To Cart</button>
</div>
    <div class="top-row">
       <div class="robot-name">
          {{ selectedRobot.head.title }}
          <span v-if="selectedRobot.head.onSale" class="sale">Sale!</span>
        </div>
        <PartSelector :parts="availableParts.heads" position="top"
          @partSelected="selectedRobot.head = $event"/>
    </div>
    <div class="middle-row">
        <PartSelector :parts="availableParts.arms" position="left"
        @partSelected="selectedRobot.leftArm = $event"/>
        <PartSelector :parts="availableParts.torsos" position="center"
          @partSelected="selectedRobot.torso = $event"/>
        <PartSelector :parts="availableParts.arms" position="right"
          @partSelected="selectedRobot.rightArm = $event"/>
    </div>
    <div class="bottom-row">
        <PartSelector :parts="availableParts.bases" position="bottom"
          @partSelected="selectedRobot.base = $event"/>
    </div>
  </div>
  <div>
    <h1>Cart</h1>
    <table>
      <thead>
        <tr>
          <th>Robot</th>
          <th class="cost">Cost</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(robot,index) in cart" :key="index">
          <td>{{ robot.head.title }} </td>
          <td class="cost">{{ toCurrency(robot.cost) }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { computed, ref, onMounted } from 'vue';
import parts from '../data/parts';
import PartSelector from './PartSelector.vue';
import { toCurrency } from '../shared/formatters';

// /**
//  * @param {number} index
//      * @param {number} length
//      */
// function getNextValidIndex(index, length) {
//   const incrementedIndex = index + 1;
//   return incrementedIndex > length - 1 ? 0 : incrementedIndex;
// }

// /**
//      * @param {number} index
//      * @param {number} length
//      */
// function getPreviousValidIndex(index, length) {
//   const deprecatedIndex = index - 1;
//   return deprecatedIndex < 0 ? length - 1 : deprecatedIndex;
// }

/**
 * @typedef {object} RobotPart
     * @property {number} id
     * @property {string} description
     * @property {string} title
     * @property {*} imageUrl
     * @property {string} type
     * @property {number} cost
     * @property {unknown} [onSale]
     */

/**
     * @typedef {object} CartRobot
     * @property {RobotPart} head
     * @property {RobotPart} leftArm
     * @property {RobotPart} torso
     * @property {RobotPart} rightArm
     * @property {RobotPart} base
     * @property {number} cost
     */
/**
 * @typedef {object} SelectedRobot
 * @property {RobotPart} head
 * @property {RobotPart} leftArm
 * @property {RobotPart} torso
 * @property {RobotPart} rightArm
 * @property {RobotPart} base
 */
// const selectedHeadIndex = ref(0);
// const selectedLeftArmIndex = ref(0);
// const selectedTorsoIndex = ref(0);
// const selectedRightArmIndex = ref(0);
// const selectedBaseIndex = ref(0);
const availableParts = parts;

/** @type {import('vue').Ref<CartRobot[]>} */
const cart = ref([]);

onMounted(() => console.log('OnMountedExecuted'));

/** @type {import('vue').Ref<SelectedRobot>} */
const selectedRobot = ref({
  head: availableParts.heads[0],
  leftArm: availableParts.arms[0],
  torso: availableParts.torsos[0],
  rightArm: availableParts.arms[0],
  base: availableParts.bases[0],
});

// const headBorderStyle = computed(() => ({
//   border: selectedRobot.value.head.onSale ? '3px solid red' : '3px solid #aaa',
// }));

// const saleBorderClass = computed(() => (selectedRobot.value.head.onSale ? 'sale-border' : ''));

const headBorderColor = computed(() => (selectedRobot.value.head.onSale ? 'red' : '#aaa'));

const addToCart = () => {
  const robot = selectedRobot.value;
  const cost = robot.head.cost +
      robot.leftArm.cost +
      robot.torso.cost +
      robot.rightArm.cost +
      robot.base.cost;
  cart.value.push({ ...robot, cost });
};
//     /**
//  * @param {number} amount
//     */
//     toMyCurrency(amount) {
//       return ToCurrency(amount);
//     },

// #region Part  Selector Methods
// const selectNextHead = () => {
//   selectedHeadIndex.value = getNextValidIndex(
//     selectedHeadIndex.value,
//     availableParts.heads.length,
//   );
// };
// const selectPreviousHead = () => {
//   selectedHeadIndex.value = getPreviousValidIndex(
//     selectedHeadIndex.value,
//     availableParts.heads.length,
//   );
// };
// const selectNextLeftArm = () => {
//   selectedLeftArmIndex.value = getNextValidIndex(
//     selectedLeftArmIndex.value,
//     availableParts.arms.length,
//   );
// };
// const selectPreviousLeftArm = () => {
//   selectedLeftArmIndex.value = getPreviousValidIndex(
//     selectedLeftArmIndex.value,
//     availableParts.arms.length,
//   );
// };
// const selectPreviousTorso = () => {
//   selectedTorsoIndex.value = getPreviousValidIndex(
//     selectedTorsoIndex.value,
//     availableParts.torsos.length,
//   );
// };
// const selectNextTorso = () => {
//   selectedTorsoIndex.value = getNextValidIndex(
//     selectedTorsoIndex.value,
//     availableParts.torsos.length,
//   );
// };
// const selectNextRightArm = () => {
//   selectedRightArmIndex.value = getNextValidIndex(
//     selectedRightArmIndex.value,
//     availableParts.arms.length,
//   );
// };
// const selectPreviousRightArm = () => {
//   selectedRightArmIndex.value = getPreviousValidIndex(
//     selectedRightArmIndex.value,
//     availableParts.arms.length,
//   );
// };
// const selectNextBaseIndex = () => {
//   selectedBaseIndex.value = getNextValidIndex(
//     selectedBaseIndex.value,
//     availableParts.bases.length,
//   );
// };
// const selectPreviousBaseIndex = () => {
//   selectedBaseIndex.value = getPreviousValidIndex(
//     selectedBaseIndex.value,
//     availableParts.bases.length,
//   );
// };
// #endregion Part  Selector Methods

</script>

<style lang="scss" scoped>
.part {
  position: relative;
  width: 200px;
  height: 200px;
  border: 3px solid #aaa;
}
// .sale-border {
//   border: 3px solid red;
// }

.top.part {
  border: 3px solid v-bind(headBorderColor);
}

.part {
  img {
    width: 200px;

  }

}

.top-row {
  display: flex;
  justify-content: space-around;
}

.middle-row {
  display: flex;
  justify-content: center;
}

.bottom-row {
  display: flex;
  justify-content: space-around;
  border-top: none;
}

.top {
  border-bottom: none;
}

.left {
  border-right: none;
}

.right {
  border-left: none;
}

.left img {
  transform: rotate(-90deg);
}

.right img {
  transform: rotate(90deg);
}

.bottom {
  border-top: none;
}

.prev-selector {
  position: absolute;
  z-index: 1;
  top: -3px;
  left: -28px;
  width: 25px;
  height: 206px;
}

.next-selector {
  position: absolute;
  z-index: 1;
  top: -3px;
  right: -28px;
  width: 25px;
  height: 206px;
}

.center .prev-selector,
.center .next-selector {
  opacity: 0.8;
}

.left .prev-selector {
  top: -28px;
  left: -3px;
  width: 179px;
  height: 25px;
}

.left .next-selector {
  top: auto;
  bottom: -28px;
  left: -3px;
  width: 179px;
  height: 25px;
}

.right .prev-selector {
  top: -28px;
  left: 24px;
  width: 179px;
  height: 25px;
}

.right .next-selector {
  top: auto;
  bottom: -28px;
  left: 24px;
  width: 179px;
  height: 25px;
}

.right .next-selector {
  right: -3px;
}

.robot-name {
  position: absolute;
  top: -25px;
  text-align: center;
  width: 100%;
}

.sale {
  color: red;
}

.content{
  position: relative;
}

.preview {
  position: absolute;
  top: -20px;
  right: 0;
  width: 310px;
  height: 310px;
  padding: 5px;
}

.preview-content {
  border: 1px solid #999;
}

.preview img {
  width: 70px;
  height: 70px;
}

.rotate-right {
  transform: rotate(90deg);
}

.rotate-left {
  transform: rotate(-90deg);
}
.add-to-cart{
  position: absolute;
  width: 310px;
  padding: 10px 20px;
  font-size: 16px;
}
td,
th{
  text-align: left;
  border: 1px solid #aaa;
  padding: 5px;
}

.cost{
  text-align: right;
}

</style>
