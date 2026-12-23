<template>
  <main>
    <Header />
    <div class="content">
      <h2 id="pageheader">Projects</h2>
      
      <div class="project-wrapper">

        <div v-for="project in projects" :key="project.Subject">
          <div class="project-main-header">
            <h3>{{ project.Subject }}</h3>
            <span v-html="project.Description" />
          </div>

          <div
            v-for="(item, index) in project.Projects"
            :key="item.Name"
            :class="[isLeftAligned(item, index) ? 'wrapper-left' : 'wrapper-right', 'wrapper']"
          >
            <div
              :class="[
                isLeftAligned(item, index) ? 'project-section-left' : 'project-section-right',
                'project-section'
              ]"
            >
              <p class="project-section-header">{{ item.Name }}</p>
              <div class="project-section-desc">
                <span v-html="item.Description" />
              </div>
            </div>
            <div class="project-section-image">
              <video
                v-if="item.Image && item.Image.endsWith('.mp4')"
                :src="item.Image"
                class="project-media project-media--clickable"
                autoplay
                loop
                muted
                playsinline
                @click="openLightbox(item)"
              ></video>
              <img 
                v-else
                :src="item.Image"
                :alt="item.Name"
                class="project-media project-media--clickable"
                loading="lazy"
                @click="openLightbox(item)"
              >
            </div>
          </div>
        </div>
      </div>
    </div>

    <div
      v-if="activeMedia"
      class="lightbox-backdrop"
      @click.self="closeLightbox"
    >
      <div class="lightbox-window" role="dialog" aria-modal="true" :aria-label="activeMedia.alt">
        <button
          type="button"
          class="lightbox-close"
          aria-label="Close preview"
          @click="closeLightbox"
        >
          &times;
        </button>

        <video
          v-if="activeMedia.isVideo"
          :src="activeMedia.src"
          class="lightbox-media"
          controls
          autoplay
          loop
          muted
          playsinline
        ></video>
        <img
          v-else
          :src="activeMedia.src"
          :alt="activeMedia.alt"
          class="lightbox-media"
        >

        <p class="lightbox-caption">{{ activeMedia.alt }}</p>
      </div>
    </div>

  </main>
</template>

<script lang="ts" setup>
import Header from '~/components/TopHeader.vue'
import { onMounted, onUnmounted, ref } from 'vue'

const activeMedia = ref<{ src: string; alt: string; isVideo: boolean } | null>(null);

interface ProjectItem {
  Name: string;
  Description: string;
  Image: string;
}
interface ProjectGroup {
  Subject: string;
  Description: string;
  Projects: ProjectItem[];
}

const projects: ProjectGroup[] = [
  {
    Subject: "Machine Learning",
    Description: String.raw`
          <p>
            Each Machine Learning project was made for an AI/ML class and
            completed in Python. The ML Models were created using the Tensorflow
            libraries, and data cleaning was done using Pandas and Numpy.<br />See
            the code for each ML project
            <a
              class="external-link"
              href="https://github.com/jabaricrenshaw/Machine-Learning"
              target="_blank"
              >here</a
            >!
          </p>
          `,
    Projects: [
      {
        Name: "Image Recognition",
        Description: String.raw`
          <p>
            Trained on the
            <a
              class="external-link"
              href="https://www.cs.toronto.edu/~kriz/cifar.html"
              target="_blank"
              >Cifar-10</a
            >
            dataset, the goal was to train a
            <a
              class="external-link"
              href="https://en.wikipedia.org/wiki/Convolutional_neural_network"
              target="_blank"
              >Convolutional Neural Network</a
            >
            that could correctly classify any one image from the dataset to one
            of ten textual descriptions.
          </p>
        `,
        Image: "images/blurry.png"
      },
      {
        Name: "N-Queens Solver",
        Description: String.raw`
          <p>
            The <i>N Queens</i> problem a.k.a
            <a
              class="external-link"
              href="https://en.wikipedia.org/wiki/Eight_queens_puzzle"
              target="_blank"
              >Eight Queens Puzzle</a
            >
            describes a challenge in placing N queens on an NxN chessboard such
            that no two queens can attack each other. The goal of this project
            was to build a
            <a
              class="external-link"
              href="https://en.wikipedia.org/wiki/Genetic_algorithm"
              target="_blank"
              >Genetic Algorithm</a
            >
            using
            <a
              class="external-link"
              href="https://deap.readthedocs.io/en/master/"
              target="_blank"
              >DEAP</a
            >
            that will determine the placement of 8 neutral queens on an 8x8
            chessboard.
          </p>
        `,
        Image: "images/queens.png"
      },
      {
        Name: "Network Intrusion Detection",
        Description: String.raw`
          <p>
            Trained on the 10% subset of the
            <a
              class="external-link"
              href="https://archive.ics.uci.edu/ml/datasets/kdd+cup+1999+data"
              target="_blank"
              >KDD ’99</a
            >
            dataset, the goal was to create a
            <a
              class="external-link"
              href="https://en.wikipedia.org/wiki/Convolutional_neural_network"
              target="_blank"
              >Fully Connected Neural Network</a
            >
            that best predicts the nature of a network connection and is able to
            categorize each a connection within two descriptions: decidedly
            "legitimate" and otherwise “untrustworthy”.
          </p>
        `,
        Image: "images/intrusion.png"
      },
      {
        Name: "Spam E-Mail Classifier",
        Description: String.raw`
          <p>
            Trained on the
            <a
              class="external-link"
              href="https://www.kaggle.com/datasets/neildavid/email-spam-classification-from-shantanu-dhakad"
              target="_blank"
              >Email Spam Classification</a
            >
            dataset found on Kaggle, this project features the use of a
            <a
              class="external-link"
              href="https://en.wikipedia.org/wiki/Convolutional_neural_network"
              target="_blank"
              >Convolutional Neural Network</a
            >
            and
            <a
              class="external-link"
              href="https://en.wikipedia.org/wiki/Recurrent_neural_network"
              target="_blank"
              >Recurrent Neural Network</a
            >
            . This project inteded to address the fact that the digital
            footprint of the average person grows with the side effect of
            greater online presence. This ML Model was trained on our dataset to
            be able to classify SPAM email using
            <a
              class="external-link"
              href="https://en.wikipedia.org/wiki/Text_segmentation#Word_segmentation"
              target="_blank"
              >tokenization</a
            >
            (in the form of word segmentation) and
            <a
              class="external-link"
              href="https://en.wikipedia.org/wiki/Tf%E2%80%93idf"
              target="_blank"
              >TF-IDF</a
            >
          </p>
        `,
        Image: "images/email.png"
      },
      {
        Name: "Yelp Business Ratings",
        Description: String.raw`
          <p>
            Trained on the
            <a
              class="external-link"
              href="https://www.yelp.com/dataset"
              target="_blank"
              >Yelp Academic</a
            >
            dataset, the goal was to create a
            <a
              class="external-link"
              href="https://en.wikipedia.org/wiki/Natural_language_processing"
              target="_blank"
              >Natural Language Processor</a
            >
            that could estimate the rating of a business out of 5 stars based on
            language used in the written reviews of that business. Language
            evaluation was done using
            <a
              class="external-link"
              href="https://en.wikipedia.org/wiki/Tf%E2%80%93idf"
              target="_blank"
              >TF-IDF</a
            >
            statistics. These statistics derived from the words in business
            reviews essentially had the power to increase or reduce the star
            rating of a business if the language used was deemed to be
            "positive" or "negative" reinforcement reflecting customer
            experience.
          </p>
        `,
        Image: "images/star.png"
      }
    ]
  },
  {
    Subject: "Games / Graphics",
    Description: "",
    Projects: [{
        Name: "Mandelbrot Set",
        Description: String.raw`
          <p>
            Made using the
            <a
              class="external-link"
              href="https://www.raylib.com/"
              target="_blank"
              >Raylib</a
            >
            development library in C++. The idea came from browsing the web
            and finding interesting math equations that could be be plotted 
            in 2D/3D space to create a 
            <a
              class="external-link"
              href="https://en.wikipedia.org/wiki/Fractal"
              target="_blank"
              >fractal</a
            >.
            I wanted to complete this project to get better at graphics development
            and working with arrays >= 2 dimensions. Other than that, it was fun and 
            just looks cool to me! The simulation is availalbe for free on GitHub 
            <a
              class="external-link"
              href="https://github.com/jabaricrenshaw/mandelbrot-set"
              target="_blank"
              >here</a
            >! View the README to get started.
          </p>
        `,
        Image: "images/mandelbrot.png"
      },
      {
        Name: "Physics Simulation",
        Description: String.raw`
          <p>
            Once again, this project was made using 
            <a
              class="external-link"
              href="https://www.raylib.com/"
              target="_blank"
              >Raylib</a
            >
            in C++. I wanted to apply the concepts of kinematics, gravity,
            and force based physics in a "real-time" environment where the
            code is as period correct as possible. I would hope that
            if this project is written well enough going forward, that
            I could begin to support others to fork this project as a good base
            for their own physics visualization ideas.
            <a
              class="external-link"
              href="https://github.com/jabaricrenshaw/Physics_Sim"
              target="_blank"
              >here</a
            >! View the README to get started.
          </p>
        `,
        Image: "images/fsx-web.mp4"
      },
      {
        Name: "Flappy Fish",
        Description: String.raw`
          <p>
            Made using the
            <a
              class="external-link"
              href="https://www.pygame.org/news"
              target="_blank"
              >PyGame</a
            >
            library for Python, it started off as an ambitious project to learn
            Python. The idea to recreate <i>"Flappy Fish"</i> was sort of
            un-original, but I figured if I could manage to complete this game
            my goal would be achieved. The game is availalbe for free. Clone the
            repo and play Flappy Fish
            <a
              class="external-link"
              href="https://github.com/jabaricrenshaw/Flappy-Fish"
              target="_blank"
              >here</a
            >!
          </p>
        `,
        Image: "images/fish-resized.png"
      },
      {
        Name: "Spider \"Walk-It\" Game",
        Description: String.raw`
          <p>
            Made using the
            <a
              class="external-link"
              href="https://www.codenameone.com/"
              target="_blank"
              >CodenameOne</a
            >
            framework for Java as a semester long class project. As being the
            successor game-based project to Flappy Fish, this project was made
            with certain design patterns in mind: Singleton for the "Player",
            Iterator for game objects with the same types. Including abstract
            classes, inheritance, and interfaces (All sorts of Java specific
            terms but translates to other OOP languages). The game is availalbe
            for free. Clone the repo and play "Walk-It"
            <a
              class="external-link"
              href="https://github.com/jabaricrenshaw/Spider-Game"
              target="_blank"
              >here</a
            >! View the README to get started.
          </p>
        `,
        Image: "images/spider.gif"
      }]
  },
  {
    Subject: "Larger Projects",
    Description: "*Projects that deserve a seperate category.",
    Projects: [{
      Name: "MITLL Racecar",
      Description: String.raw`
        <p>
          As part of a project of employment, I built a self-driving rc car meant to follow lines,
          navigate paths between walls, and respond with movement based on stimuli (i.e. QR code).
          The original project was created by the MIT Lincoln Laboratory
          Read more about this experience on my
          <a
            class="external-link"
            href="/resume"
            target="_blank"
            >resume</a
          >!
          Build your own self-driving rc car following this
          <a
            class="external-link"
            href="https://mitll-racecar-mn.readthedocs.io/en/latest/"
            target="_blank"
            >guide</a
          >!
        </p>
      `,
      Image: "images/rc_1.jpg"
    },
    {
      Name: "Peoplesense Dashboard",
      Description: String.raw`
        <p>
          This project was completed as a capstone project with a group total
          of 8 members. The dashboard application is a web-based product which
          displays the current or historical occupancy counts of Amtrak trains
          in N. California. The dashboard fully customizable using widgets and
          users are tracked by Amtrak agencies via login authentication. This
          project was a complete overhaul of our client's existing solution
          and involved web development, database management, and project
          deployment for public use. Since the project was accepted by our client,
          the current owner of the codebase is
          <a
            class="external-link"
            href="http://www.glocol.net/"
            target="_blank"
            >Glocol Networks</a
          >.
        </p>
      `,
      Image: "images/dashboard-resized.png"
    }]
  }
]

const flatIndexMap = new Map<ProjectItem, number>();
let runningIndex = 0;
for (const group of projects){
  for (const item of group.Projects){
    flatIndexMap.set(item, runningIndex++);
  }
}

function isLeftAligned(item: ProjectItem, fallbackIndex: number): boolean {
  const idx = flatIndexMap.get(item) ?? fallbackIndex;
  return idx % 2 === 0;
}


function openLightbox(item: ProjectItem){
  if (!item?.Image) return;

  activeMedia.value = {
    src: item.Image,
    alt: item.Name || 'Project preview',
    isVideo: item.Image.endsWith('.mp4'),
  };
}

function closeLightbox(){
  activeMedia.value = null
}

function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && activeMedia.value) {
    closeLightbox();
  }
}

onMounted(() => window.addEventListener('keydown', handleKeyDown));
onUnmounted(() => window.removeEventListener('keydown', handleKeyDown));

</script>

<style>
.external-link {
  text-decoration: none;
  color: orange;
  font-style: italic;
}
</style>

<style lang="css" scoped>
main {
  min-height: 100vh;
}
.content {
  background-color: #212121;
  width: 100%;
  padding-top: 10px;
  color: white;
}
#pageheader {
  text-align: center;
  color: white;
}
.wrapper{
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  padding-bottom: 50px;
}
.wrapper-left{
  flex-direction: row;
}
.wrapper-right{
  flex-direction: row-reverse;
}
.project-wrapper {
  display: flex;
  flex-direction: column;
  padding: 0 3%;
  margin: auto;
  max-width: 1050px;
}
.project-section {
  text-align: left;
  width: 60%;
}

.project-section-image {
  width: 40%;
  display: flex;
  justify-content: center;
}

.project-media {
  max-height: 170px;
  max-width: 100%;
  width: auto;
  height: auto;
  object-fit: contain;
}

.project-section-desc {
  padding-top: 2px;
}
.project-main-header {
  display: flex;
  flex-direction: column;
  justify-content: center;
  text-align: center;
  margin: auto;
  width: 85%;
  padding-bottom: 10px;
  padding-top: 20px;
}
.project-section-header {
  font-weight: bold;
  border-bottom: 1px solid white;
  padding-bottom: 2px;
  font-style: italic;
}
.project-section-left {
  padding-right: 25px;
}
.project-section-right {
  padding-left: 25px;
}

.project-media--clickable {
  cursor: pointer;
  transition: transform 0.15s ease, opacity 0.15s ease;
}
.project-media--clickable:hover {
  opacity: 0.9;
  transform: scale(1.02);
}

.lightbox-backdrop {
  position: fixed;
  inset: 0;
  z-index: 1000;
  background-color: rgba(0, 0, 0, 0.78);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
}
.lightbox-window {
  position: relative;
  background-color: #181818;
  border: 1px solid rgba(255, 255, 255, 0.14);
  border-radius: 10px;
  padding: 18px 20px 14px;
  max-width: min(92vw, 960px);
  max-height: 90vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  box-shadow: 0 24px 70px rgba(0, 0, 0, 0.85);
}
.lightbox-media {
  max-width: 100%;
  max-height: 76vh;
  width: auto;
  height: auto;
  object-fit: contain;
  border-radius: 6px;
}
.lightbox-close {
  position: absolute;
  top: 8px;
  right: 12px;
  background: transparent;
  border: none;
  color: #ffffff;
  font-size: 28px;
  line-height: 1;
  cursor: pointer;
  padding: 2px 6px;
  opacity: 0.8;
}
.lightbox-close:hover {
  opacity: 1;
}
.lightbox-caption {
  margin: 10px 0 0;
  color: #e5e5e5;
  font-size: 0.95rem;
  text-align: center;
}
</style>
