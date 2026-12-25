<script setup lang="ts">
import mediadeckImg from './assets/works/mediadeck.webp'
import magicFlightTitleImg from './assets/works/magic-flight-title.webp'
import magicFlightPlayImg from './assets/works/magic-flight-play.webp'
import caliphAuctionImg from './assets/works/caliph-auction.webp'

interface Work {
  name: string
  summary: string
  /** 先頭のリンクは画像のリンク先にもなる */
  links: { label: string; url: string }[]
  /** 2枚あるときは、2枚目を手前に重ねる */
  images: { src: string; width: number; height: number; alt: string }[]
}

const works: Work[] = [
  {
    name: 'MediaDeck',
    summary: 'PCに溜まった写真や動画を、まとめて眺めて探せるWindowsアプリ。',
    links: [
      { label: 'サイト', url: 'https://mediadeck.xm-i.net/' },
      { label: 'Microsoft Store', url: 'https://apps.microsoft.com/detail/9p4g7d3p2xm4' },
      { label: 'GitHub', url: 'https://github.com/xm-i/MediaDeck' }
    ],
    images: [
      {
        src: mediadeckImg,
        width: 994,
        height: 619,
        alt: 'MediaDeckの画面。フォルダの一覧、写真と動画のサムネイル、選んだファイルの詳細が並んでいる'
      }
    ]
  },
  {
    name: 'MAGIC FLIGHT',
    summary:
      '90年代後半のNECのパソコンなどに入っていたタイピングソフトを、ブラウザで再現したもの。',
    links: [{ label: 'ゲームページへ', url: '/magic-flight/' }],
    images: [
      {
        src: magicFlightTitleImg,
        width: 1300,
        height: 1000,
        alt: 'MAGIC FLIGHTのタイトル画面。三日月の夜空を、ほうきに乗った魔女が飛んでいる'
      },
      {
        src: magicFlightPlayImg,
        width: 1300,
        height: 1000,
        alt: 'プレイ中の画面。「なにぬねの」のお題の下に、次に打つキーが光るキーボードと両手の絵が出ている'
      }
    ]
  },
  {
    name: 'カリフオークション',
    summary: '社会問題になったペニーオークションを、サクラのBOTごと再現したデモサイト。',
    links: [
      { label: 'サイト', url: 'https://www.caliphauction.com/' },
      { label: 'GitHub（フロントエンド）', url: 'https://github.com/xm-i/CaliphAuctionFront' },
      { label: 'GitHub（バックエンド）', url: 'https://github.com/xm-i/CaliphAuctionBackend' }
    ],
    images: [
      {
        src: caliphAuctionImg,
        width: 1398,
        height: 1122,
        alt: 'カリフオークションの画面。魔法のランプから出た煙の上に、終了間近のスマートフォンと、100円台からの商品が並んでいる'
      }
    ]
  }
]
</script>

<template>
  <div class="page">
    <header class="site-header">
      <h1 class="site-name">xm-i.net</h1>
      <a href="https://github.com/xm-i">GitHub</a>
    </header>

    <main>
      <article v-for="work in works" :key="work.name" class="work">
        <h2>{{ work.name }}</h2>
        <p>{{ work.summary }}</p>
        <ul class="links">
          <li v-for="link in work.links" :key="link.url">
            <a :href="link.url">{{ link.label }}</a>
          </li>
        </ul>
        <a class="shot" :class="{ stacked: work.images.length > 1 }" :href="work.links[0].url">
          <img
            v-for="image in work.images"
            :key="image.src"
            :src="image.src"
            :width="image.width"
            :height="image.height"
            :alt="image.alt"
          />
        </a>
      </article>
    </main>

    <footer class="site-footer">
      <p>&copy; 2026 xm-i</p>
    </footer>
  </div>
</template>

<style scoped>
.work + .work {
  margin-top: 96px;
}

.work h2 {
  font-size: 2rem;
  line-height: 1.4;
}

.work p {
  margin-top: 4px;
}

.links {
  display: flex;
  flex-wrap: wrap;
  gap: 0 20px;
  margin-top: 4px;
  list-style: none;
}

.links a {
  display: inline-block;
  padding-block: 6px;
}

.shot {
  display: block;
  margin-top: 16px;
}

.shot img {
  width: 100%;
  box-shadow: var(--shadow);
}

.stacked img {
  width: 62%;
}

.stacked img + img {
  position: relative;
  margin: -25% 0 0 38%;
}

@media (max-width: 640px) {
  .work + .work {
    margin-top: 48px;
  }

  .work h2 {
    font-size: 1.5rem;
  }

  .shot {
    margin-top: 8px;
  }

  .stacked img {
    width: 74%;
  }

  .stacked img + img {
    margin: -30% 0 0 26%;
  }
}
</style>
