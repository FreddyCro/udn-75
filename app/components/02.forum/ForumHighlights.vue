<!--
  現場精彩活動清單：資料來自 locales/section2.json 的 highlights。
  顯隱由外層 <Forum> 的 highlightsVisible 控制（預設顯示，?highlights=0 藏起）。
  縮圖的 img 留空即顯示虛線佔位，填入路徑就自動換成實圖、不需改程式碼
  （同 <ForumEvent> 的講者照片作法）。

  每場：照片／日期＋場次標籤／標題／內文／「相關報導」切換鈕 → 展開三則外連報導。
  動態參考 temp/site/index.html（設計提供的 demo）：
  - 切換鈕：hover 橘框橘字；展開時橘底白字、箭頭轉 180°
  - 報導面板：grid-template-rows 0fr → 1fr 展開
  - 每則報導 hover：文字 scale(1.05)、圓鈕 scale(1.2) 並轉橘（Figma 標註 #文字/圖示）

  版式（Figma「更新(7/29)」頁的「精彩活動」section）：
  - mob（414）：直排，照片滿欄、文字在下，切換鈕置中
  - pad（768）：直排，照片 340 置中，容器固定 768 內縮 119（＝內容欄 530），切換鈕置中
  - pc（1280）：照片左（363）／文字右（494），gap 32，整組 889 置中，切換鈕靠右
-->
<script setup lang="ts">
import str from '@/locales/section2.json';
import { gaClickNews } from '~/utils/tracking-event';
import { refreshScrollTriggers } from '@/utils/scroll-trigger';

const { heading, cta, items } = str.highlights;

// 「相關報導」與外連報導的 hover／click 音效。useSfx() 一定要在 setup 期間取（它此刻要讀
// runtimeConfig，見 useSfx.ts）；音效池由 app.vue 的 <AppSfx> 持有，開關關著時靜默。
const { play } = useSfx();

// 各場的展開狀態（索引對 items）。
const openState = ref<boolean[]>(items.map(() => false));

const toggle = (i: number) => {
  play('sfx01Short');
  openState.value[i] = !openState.value[i];
};

// ⚠️ 展開／收合會改變本區塊的高度 → 下方所有 ScrollTrigger（ForumCorePath 的設計線、
//    Blessing 的覆蓋過場…）的起訖點都會偏掉。ScrollTrigger 只在視窗 resize 時自動重算，
//    內容長高它不知道，故在面板動畫**結束後**手動重算一次（動畫中逐幀重算太貴，
//    且 0.35s 內的偏差使用者看不到）。只認 grid-template-rows 這一條，避免子元素的
//    transform transition（hover 放大）冒泡上來也觸發。
const onDropTransitionEnd = (e: TransitionEvent) => {
  if (e.target !== e.currentTarget || e.propertyName !== 'grid-template-rows') return;
  refreshScrollTriggers();
};
</script>

<template>
  <section class="highlights">
    <!-- 標題在 pad／mob 稿是兩行、pc 稿一行 → 斷點由 <br> 控制（稿的斷句不是自然折行
         能撞到的位置，交給瀏覽器會斷在「系」之後）。heading 因此存成兩段字串。 -->
    <h3 class="highlights__heading">
      {{ heading[0] }}<br class="highlights__heading-break" />{{ heading[1] }}
    </h3>

    <ul class="highlights__list">
      <li v-for="(item, i) in items" :key="item.id" class="highlights__item">
        <!-- 縮圖只有一張橫幅（無 _pc/_pad/_mob 後綴，僅 @2x ＋ WebP 密度變體）
             → srcset 收成單一組、use-prefix 關掉，同 <ForumEvent> 的講者照。
             不收的話三個斷點會各產一組指向同一個檔的 <source>（6 個，全同源）。 -->
        <UPic
          v-if="item.img"
          :src="item.img"
          :use-prefix="false"
          :srcset="['mob']"
          :alt="item.title"
          classname="highlights__thumb"
        />
        <span v-else class="highlights__thumb-slot" aria-hidden="true" />

        <div class="highlights__detail">
          <p class="highlights__meta">
            <span>{{ item.date }}</span>
            <span class="highlights__meta-sep" aria-hidden="true" />
            <span>{{ item.tag }}</span>
          </p>
          <p class="highlights__title">{{ item.title }}</p>
          <p class="highlights__excerpt">{{ item.excerpt }}</p>

          <div class="highlights__toggle-row">
            <button
              :id="item.id"
              type="button"
              class="highlights__toggle"
              :aria-expanded="openState[i]"
              :aria-controls="`${item.id}-links`"
              @mouseenter="play('sfx01Short')"
              @click="toggle(i)"
            >
              <span class="highlights__toggle-label">{{ cta }}</span>
              <svg class="highlights__chevron" viewBox="0 0 16 16" aria-hidden="true">
                <path d="M3 6l5 5 5-5" />
              </svg>
            </button>
          </div>

          <!-- 收合時 inert：0fr 只是視覺上壓扁，裡面的連結仍可被 Tab 到／讀屏念到。 -->
          <div
            :id="`${item.id}-links`"
            class="highlights__drop"
            :class="{ 'is-open': openState[i] }"
            :inert="!openState[i]"
            @transitionend="onDropTransitionEnd"
          >
            <div class="highlights__drop-inner">
              <ul class="highlights__links">
                <li v-for="(link, j) in item.links" :key="link.href">
                  <a
                    :id="`${item.id}-link-${j + 1}`"
                    class="highlights__link"
                    :href="link.href"
                    target="_blank"
                    rel="noopener"
                    @mouseenter="play('sfx01Short')"
                    @click="play('sfx01Short'); gaClickNews(item.gaTerm)"
                  >
                    <span class="highlights__link-label">{{ link.title }}</span>
                    <span class="highlights__arrow" aria-hidden="true" />
                  </a>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </li>
    </ul>
  </section>
</template>

<style lang="scss" scoped>
// 本檔為 mobile-first：基底＝mob 稿（≤767），rwd-min('tablet')＝pad 稿、
// rwd-min('pc')＝pc 稿。
//
// 容器：pad 固定 768 置中再內縮 119（＝稿的內容欄 530），同 .sec2__path／.sec2__forum4
// 的作法 —— 流動容器會讓內容欄在每個視窗寬度長得不一樣。pc 則收成 889
// （＝363 ＋ gap 32 ＋ 494），置中後與 1280 稿的座標一致。
//
// ⚠️ 段首留白（mob 100 / pad 64 / pc 32）是本區自己的稿值。mob 那 100 原本被併在
//    <ForumEvent> --youth 的 padding-bottom 180 裡（80 ＋ 100），補上這裡的同時
//    那邊已扣回 80 —— 兩邊都留了註解，改一邊要記得看另一邊。
.highlights {
  padding: 100px 26px 64px;

  @include rwd-min('tablet') {
    max-width: 768px;
    margin: 0 auto;
    padding: 64px 119px;
  }

  @include rwd-min('pc') {
    max-width: 889px;
    padding: 32px 0 64px;
  }
}

// 段落標題：mob_H2 32/46、pad／pc 稿同為 pc_H2 42/56，皆 Light 置中。
.highlights__heading {
  margin: 0 0 32px;
  font-size: 32px;
  font-weight: 300;
  line-height: 46px;
  text-align: center;

  @include rwd-min('tablet') {
    margin-bottom: 54px;
    font-size: 42px;
    line-height: 56px;
  }

  @include rwd-min('pc') {
    margin-bottom: 32px;
  }
}

// pc 稿標題單行 → 把 pad／mob 的斷行收掉。
.highlights__heading-break {
  @include rwd-min('pc') {
    display: none;
  }
}

.highlights__list {
  margin: 0;
  padding: 0;
  list-style: none;
}

// 每列：mob／pad 直排（照片上、文字下），pc 轉橫排（照片左、文字右）。
// ⚠️ .highlights__item 是設計線的 optional 錨點（見 forum-node-path.ts 的 HL_ITEM），
//    class 名不可改。
.highlights__item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;

  & + & {
    margin-top: 60px;
  }

  @include rwd-min('tablet') {
    & + & {
      margin-top: 48px;
    }
  }

  @include rwd-min('pc') {
    flex-direction: row;
    align-items: flex-start;
    justify-content: center;
    gap: 32px;

    & + & {
      margin-top: 32px;
    }
  }
}

// UPic 的外層是 <picture class="u-pic">，它才是 flex item，故寬度要掛在它身上；
// 只設內層 <img> 會讓 picture 自行伸縮而跑版（<ForumEvent> 有同一坑的紀錄）。
// mob 稿照片滿欄（362 ＝ 414 − 26×2）、pad 稿 340 置中、pc 稿 363。
.highlights__item :deep(.u-pic) {
  display: block;
  width: 100%;

  @include rwd-min('tablet') {
    width: 340px;
  }

  @include rwd-min('pc') {
    flex: 0 0 363px;
    width: 363px;
  }
}

// UPic 把 classname 掛在內層 <img>，scoped 選不到，故用 :deep。
// 三份稿的照片都是 3:2（363×242／340×227／362×241），故只留 aspect-ratio 不寫死高度。
:deep(.highlights__thumb) {
  display: block;
  width: 100%;
  height: auto;
  aspect-ratio: 3 / 2;
  object-fit: cover;
}

// 縮圖佔位：尺寸同實圖，虛線語彙同 <ForumEvent> 的講者照片 placeholder。
.highlights__thumb-slot {
  width: 100%;
  aspect-ratio: 3 / 2;
  border: 1px dashed var(--accent);

  @include rwd-min('tablet') {
    width: 340px;
  }

  @include rwd-min('pc') {
    flex: 0 0 363px;
    width: 363px;
  }
}

.highlights__detail {
  display: flex;
  flex-direction: column;
  width: 100%;
  min-width: 0;

  @include rwd-min('pc') {
    flex: 0 0 494px;
    width: 494px;
  }
}

// 日期｜場次：mob_H6／pc_H6 同為 16/24 Regular，dark gray。
.highlights__meta {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  margin: 0;
  color: var(--color-gray);
  font-size: 16px;
  font-weight: 400;
  line-height: 24px;
}

.highlights__meta-sep {
  width: 1px;
  height: 14px;
  margin: 0 8px;
  background: currentColor;
  opacity: 0.6;
}

// 標題：mob_H4 22/36；pad／pc 為 pc_H4 28/46。三份稿皆靠左。
.highlights__title {
  margin: 4px 0 0;
  font-size: 22px;
  font-weight: 400;
  line-height: 36px;

  @include rwd-min('tablet') {
    font-size: var(--text-h4);
    line-height: var(--text-h4--line-height);
  }
}

// 內文：P 18/36 Light，稿的灰是 #686868 ＠80%（＝ .sec2 的 --color-gray 加透明度），
// 不是 --color-gray-light。
.highlights__excerpt {
  margin: 8px 0 0;
  color: inherit;
  opacity: 0.8;
  font-size: var(--text-body);
  font-weight: 300;
  line-height: var(--text-body--line-height);
  text-align: justify;
}

// 切換鈕列：mob／pad 置中、pc 靠右（同稿）。
.highlights__toggle-row {
  display: flex;
  justify-content: center;
  margin-top: 16px;

  @include rwd-min('pc') {
    justify-content: flex-end;
  }
}

// 「相關報導」：Figma component「button pc report」—— 高 42、padding 8/32、gap 8、
// 框 0.5px，字 Button_S 15/26 Light tracking 10%（文字 80%）。
// 狀態：default 灰框 → hover 橘框橘字 → 展開（property 1 = click）橘底白字、箭頭轉上。
.highlights__toggle {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  height: 42px;
  padding: 8px 32px;
  border: 0.5px solid var(--color-gray);
  background: #fff;
  color: var(--color-gray);
  font: inherit;
  font-size: 15px;
  font-weight: 300;
  line-height: 26px;
  letter-spacing: 0.1em;
  cursor: pointer;
  transition:
    background-color 0.2s ease,
    border-color 0.2s ease,
    color 0.2s ease;

  &:hover {
    border-color: var(--color-orange);
    color: var(--color-orange);
  }

  &[aria-expanded='true'] {
    border-color: var(--color-orange);
    background: var(--color-orange);
    color: #fff;
  }

  &:focus-visible {
    outline: 2px solid var(--color-orange);
    outline-offset: 3px;
  }
}

.highlights__toggle-label {
  opacity: 0.8;

  .highlights__toggle[aria-expanded='true'] & {
    opacity: 1;
  }
}

.highlights__chevron {
  width: 16px;
  height: 16px;
  transition: transform 0.3s ease;

  path {
    fill: none;
    stroke: currentColor;
    stroke-width: 1.4;
  }

  .highlights__toggle[aria-expanded='true'] & {
    transform: rotate(180deg);
  }
}

// 報導面板的展開：grid-template-rows 0fr ↔ 1fr，內層 overflow hidden。
// 高度不必量、內容換行數變了也照樣對（同 temp/site 的 demo 作法）。
.highlights__drop {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 0.35s ease;

  &.is-open {
    grid-template-rows: 1fr;
  }
}

.highlights__drop-inner {
  overflow: hidden;
  min-height: 0;
}

// 面板：padding 24/16、列距 8、#fafafa 底、0.5px #d9d9d9 框（三份稿同）。
.highlights__links {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin: 16px 0 0;
  padding: 24px 16px;
  border: 0.5px solid var(--color-line);
  background: var(--color-white-light);
  list-style: none;
}

// 每則報導：文字左、圓鈕右。mob Button_S 15/26 Light tracking 10%；pad／pc 18/36 Light。
.highlights__link {
  display: flex;
  align-items: center;
  gap: 8px;
  color: var(--color-gray);
  font-size: 15px;
  font-weight: 300;
  line-height: 26px;
  letter-spacing: 0.1em;
  text-decoration: none;

  @include rwd-min('tablet') {
    font-size: var(--text-body);
    line-height: var(--text-body--line-height);
    letter-spacing: 0;
  }

  &:focus-visible {
    outline: 2px solid var(--color-orange);
    outline-offset: 2px;
  }
}

// hover 文字放大 1.05（Figma 標註）：以左緣為軸，max-width 預先扣掉放大量，
// 放大後才不會撞到右邊的圓鈕。
.highlights__link-label {
  flex: 0 1 auto;
  max-width: calc((100% - 34px) / 1.05);
  margin-right: auto;
  transform-origin: left center;
  transition: transform 0.25s ease;

  // pc 欄寬只剩 405.7px（(494 − 32 − 34) / 1.05），22 字上下的標題幾乎貼齊上限，
  // 縮放／DPR 進位就會折行。palt 把全形標點（「」《》：）收成半形字幅，漢字不變；
  // 子集字型有保留此 feature，字型不支援時 CSS 自動忽略、退回原寬。
  @include rwd-min('pc') {
    font-feature-settings: 'palt';
  }

  .highlights__link:hover &,
  .highlights__link:focus-visible & {
    transform: scale(1.05);
  }
}

// 圓鈕：灰色線框態／橘底 hover 態各佔一層 pseudo-element 交叉淡入，hover 再 scale(1.2)
// （Figma 標註）。作法同 <MediaList>：hover 素材是雙色（橘底＋白箭頭），mask 上色做不出來，
// 只能整張當 background 圖；灰色態素材單色，維持 mask 上色。
// mask 不能掛在本體上，否則 ::after 的橘圓會被裁成箭頭形。
.highlights__arrow {
  position: relative;
  flex: none;
  width: 26px;
  height: 26px;
  transition: transform 0.25s ease;

  &::before,
  &::after {
    content: '';
    position: absolute;
    inset: 0;
    transition: opacity 0.25s ease;
  }

  &::before {
    background: var(--color-gray);
    mask: url('../../assets/img/udn75_arrow_circle.svg') no-repeat center / contain;
    -webkit-mask: url('../../assets/img/udn75_arrow_circle.svg') no-repeat center / contain;
  }

  &::after {
    background: url('../../assets/img/udn75_arrow_circle_hover.svg') no-repeat center /
      contain;
    opacity: 0;
  }

  .highlights__link:hover &,
  .highlights__link:focus-visible & {
    transform: scale(1.2);

    &::before {
      opacity: 0;
    }

    &::after {
      opacity: 1;
    }
  }
}
</style>
