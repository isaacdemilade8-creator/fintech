<template>
  <main>
    <Hero />
    <div class="sectioning">
      <div class="sectiontwo">
        <div class="text"><h2>Stay in control of your money with a Carbon account</h2></div>
        <div class="img">
          <img class="bind" :src="sectiontwoback" alt="" />
          <img class="binded" :src="sectiontwoimg" alt="" />
        </div>
      </div>
      <div class="over">
        <div class="imgss">
          <span class="imgso"><img class="imgo" :src="dig" alt="" /></span>
          <p>Digital Esusu/Ajo</p>
        </div>
        <div class="imgss">
          <span class="imgst"><img class="imgt" :src="freecre" alt="" /></span>
          <p>Free credit report</p>
        </div>
        <div class="imgss">
          <span class="imgsh"><img class="imgh" :src="tick" alt="" /></span>
          <p>Monthly interest payout on your account</p>
        </div>
      </div>
    </div>
    <div class="nextup">
      <div class="text">
        <h1>Instant Loans</h1>
        <p>
          We make access to loans simple and easy. No guarantors, collaterals or long forms. Apply
          24/7 and receive funds in your Carbon account instantly. Unlock higher loan amounts and
          lower interest rates by repaying loans on time.
        </p>
      </div>
      <div class="img">
        <img class="ribbon" src="@/assets/ribbon.png" alt="" /><img
          class="woman"
          src="@/assets/woman.png"
          alt=""
        /><img class="rate" src="@/assets/rate.png" alt="" />
      </div>
    </div>
    <div class="nextdiv">
      <div class="img">
        <div class="smaller"></div>
        <div class="smallcir"></div>
        <img class="man" :src="man" />
        <div class="basket">
          <img :src="basket" alt="" />
        </div>
        <div class="circle"></div>
      </div>
      <div class="text">
        <h1>Shop now, pay later for pretty much anything</h1>
        <p>
          Buy anything, shop anywhere, pay with Carbon Zero. This feature lets you spread the cost
          of anything into 4 installments at 0% interest.
        </p>
      </div>
    </div>
    <div class="random">
      <div class="text">
        <h1>Save</h1>
        <p>
          Earn up to 20% interest on your savings. That’s on a 12-month fixed Cash vault savings
          plan with a ₦50,000 minimum deposit to open. (Fixed means the money will be locked away
          for 12 months while you earn interest on it)
        </p>
      </div>
      <div class="imgs">
        <img class="stuffs" :src="stuffs" alt="" />
        <img class="tsrokes" :src="tsrokes" alt="" />
        <img class="hunk" :src="hunk" alt="" />
        <img class="lookdia" :src="lookdia" alt="" />
        <img class="csp" :src="csp" alt="" />
      </div>
    </div>

    <div class="spend">
      <div class="img">
        <img class="womholdcard" :src="womholdcard" alt="" />
      </div>
      <div class="text">
        <h1>Spend</h1>
        <p>
          Our debit card <span>#PinkPassport</span> is much more than its good looks. Make online or
          offline payments with ease, get instant payment notifications, manage card security in app
          and also enjoy the benefits of spreading payments and earning monthly cashback.
        </p>
      </div>
    </div>
    <div class="perc">
      <div class="img">
        <img class="telep" :src="telep" alt="" />
      </div>
      <div class="text">
        <h1>
          We’re here to help you
        </h1>
        <p>
          You can email us on the app, slide into our DMs. However you choose to reach out, there’ll always be a friendly person there to make your life easy. Get to know our information’s center in case of emergencies.
        </p>
      </div>
    </div>
    <div class="faq">
      <h1>Want to know more about our loans?</h1>
      <input type="faqs" placeholder="Loan information," />
      <button class="btn">
      <Button text="Learn more here" />
      </button>
    </div>
    <div class="last">
      <img :src="stars" alt="" />
      <h1>Join over 5 million people who are changing the way they bank</h1>
      <button class="btn">
      <Button text="Learn more here" />
      </button>
    </div>
  </main>
</template>

<script>
import Hero from '@/components/Hero.vue'
import sectiontwoimg from '@/assets/sectiontwoimg.png'
import sectiontwoback from '@/assets/sectiontwoback.png'
import dig from '@/assets/dig.png'
import freecre from '@/assets/freecre.png'
import tick from '@/assets/tick.png'
import man from '@/assets/man.png'
import basket from '@/assets/basket.png'
import stuffs from '@/assets/stuffs.png'
import csp from '@/assets/csp.png'
import hunk from '@/assets/hunk.png'
import lookdia from '@/assets/lookdia.png'
import tsrokes from '@/assets/tsrokes.png'
import womholdcard from '@/assets/womholdcard.png'
import telep from '@/assets/telep.png'
import Button from '@/components/Button.vue'
import stars from '@/assets/stars.png'

export default {
  components: { Hero, Button },
  data() {
    return {
      sectiontwoimg,
      sectiontwoback,
      dig,
      freecre,
      tick,
      man,
      basket,
      stuffs,
      csp,
      hunk,
      lookdia,
      tsrokes,
      womholdcard,
      telep,
      stars
    }
  },
}
</script>

<style lang="scss" scoped>
main {
  align-items: center;
  justify-content: center;
  background-color: white;

  .sectiontwo {
    margin-top: 1rem;
    background-color: #f5f5f5;
    padding: 4rem 10rem;
    color: #2e1661;
    width: 100%;
    height: 20rem;
    display: flex;
    gap: 5rem;
    align-items: center;

    h2 {
      font-family: 'Poppins', sans-serif;
      font-weight: 600;
      font-size: 2.5rem;
      max-width: 40rem;
      // border: 2px solid red;
      height: 100%;
    }

    .img {
      display: flex;
      justify-content: center;
      align-items: center;
      // border: 2px solid blue;
      width: 50%;

      .binded {
        width: 20.5rem;
        height: auto;
        border-radius: 10px;
        z-index: 10;
        position: absolute;
      }

      .bind {
        position: absolute;
        width: 10rem;
        height: 7rem;
        border-radius: 10px;
        z-index: 5;
        // border: 2px solid blue;
        right: 16.5rem;
        bottom: -11.5rem;
      }
    }
  }

  .over {
    width: 70%;
    justify-content: center;
    align-items: center;
    justify-self: center;
    height: 9rem;
    background-color: #ffffff;
    box-shadow: 0px 5px 5px 2px rgba(255, 0, 91, 0.1);
    position: relative;
    bottom: 3.5rem;
    z-index: 15;
    border-radius: 12px;
    display: flex;
    gap: 5rem;

    p {
      font-family: 'Poppins', sans-serif;
      font-weight: 500;
      font-size: 1.3rem;
      color: rgba(104, 113, 137, 1);
      text-align: center;
      display: inline;
      max-width: 15rem;
      text-align: left;
    }

    .imgss {
      gap: 1rem;

      .imgso,
      .imgst,
      .imgsh {
        // border: 2px solid red;
        width: 3.5rem;
        height: 3.5rem;
        justify-content: center;
        align-items: center;
        padding: 0.75rem 0 0 0.75rem;
        border-radius: 12px;
      }

      .imgso {
        background-color: rgba(255, 0, 91, 1);
      }
      .imgst {
        background-color: rgba(0, 244, 228, 1);
      }
      .imgsh {
        background-color: rgba(187, 138, 250, 1);
      }

      .imgo,
      .imgt,
      .imgh {
        width: 2rem;
        height: 2rem;
        margin-right: 1rem;
        border-radius: 10px;
        //   border: 2px solid blue;
      }
    }

    div {
      display: flex;
      align-items: center;
      justify-content: center;
    }
  }

  .nextup {
    width: 80%;
    height: 20rem;
    // background-color: #f5f5f5;
    margin-top: 5rem;
    // border: 2px solid red;
    display: flex;
    justify-self: center;

    .text {
      // border: 2px solid blue;
      height: 100%;
      width: 60%;
      padding: 3rem;
      display: flex;
      flex-direction: column;
      justify-content: center;

      h1 {
        font-family: 'Poppins', sans-serif;
        font-weight: 600;
        font-size: 2.5rem;
        max-width: 40rem;
        margin: 0 0 1rem 0;
        color: #2e1661;
      }

      p {
        font-family: 'Poppins', sans-serif;
        font-weight: 500;
        font-size: 1.2rem;
        line-height: 1.2rem;
        color: rgba(104, 113, 137, 1);
        max-width: 40rem;
        margin: 0;
      }
    }

    .img {
      // border: 2px solid green;
      height: 100%;
      width: 40%;
      display: flex;
      flex-direction: column;

      .woman {
        width: 60%;
        height: 60%;
        border-radius: 12px;
        box-shadow: 10px 10px 1px 1px rgba(255, 0, 91, 1);
        z-index: 50;
        // margin-top: 4rem;
      }

      .rate {
        width: 12rem;
        z-index: 100;
        position: relative;
        bottom: 3rem;
        left: 3rem;
      }

      .ribbon {
        width: 5rem;
        z-index: 0;
        position: relative;
        left: 17rem;
        top: 2rem;
      }
    }
  }

  .nextdiv {
    // border: 2px solid red;
    width: 80%;
    height: 30rem;
    border-radius: 15px;
    justify-self: center;
    background-color: rgba(229, 254, 252, 1);
    display: flex;
    margin-top: 5rem;

    .img {
      // border: 2px solid red;
      width: 50%;
      height: 100%;
      justify-items: right;
      align-content: center;
      padding-top: 4rem;

      .man {
        width: 35%;
        height: 35%;
        border-radius: 12px;
        position: relative;
        right: 3rem;
        z-index: 10;
      }

      .basket {
        width: 15%;
        height: 16%;
        // border: 2px solid red;
        border-radius: 10px;
        justify-items: center;
        align-content: center;
        background-color: rgba(46, 22, 97, 1);
        position: relative;
        right: 13rem;
        bottom: 2.5rem;
        z-index: 15;

        img {
          width: 40%;
        }
      }

      .circle {
        // border: 2px solid red;
        background-color: rgba(255, 0, 91, 1);
        width: 5rem;
        height: 5rem;
        position: relative;
        z-index: 0;
        border-radius: 50%;
        bottom: 7rem;
        right: 1rem;
      }

      .smallcir {
        // border: 2px solid red;
        width: 2rem;
        height: 2rem;
        position: relative;
        z-index: 100;
        right: 14.5rem;
        top: 3.5rem;
        border-radius: 50%;
        background-color: rgba(187, 138, 250, 1);
      }

      .smaller {
        // border: 2px solid red;
        width: 1.5rem;
        height: 1.5rem;
        position: relative;
        right: 17rem;
        top: 7rem;
        border-radius: 50%;
        background-color: rgba(187, 138, 250, 1);
      }
    }

    .text {
      // border: 2px solid blue;
      height: 100%;
      width: 60%;
      padding: 3rem;
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding-bottom: 10rem;

      h1 {
        font-family: 'Poppins', sans-serif;
        font-weight: 600;
        font-size: 2.5rem;
        max-width: 40rem;
        margin: 0 0 0.5rem 0;
        color: #2e1661;
        line-height: 3rem;
      }

      p {
        font-family: 'Poppins', sans-serif;
        font-weight: 500;
        font-size: 1.2rem;
        line-height: 1.2rem;
        color: rgba(104, 113, 137, 1);
        max-width: 35rem;
        margin: 0;
      }
    }
  }

  .random {
    width: 80%;
    height: 20rem;
    // background-color: #f5f5f5;
    margin-top: 5rem;
    // border: 2px solid red;
    display: flex;
    justify-self: center;

    .text {
      // border: 2px solid blue;
      height: 100%;
      width: 60%;
      padding: 3rem;
      display: flex;
      flex-direction: column;
      justify-content: center;

      h1 {
        font-family: 'Poppins', sans-serif;
        font-weight: 600;
        font-size: 2.5rem;
        max-width: 40rem;
        margin: 0 0 1rem 0;
        color: #2e1661;
      }

      p {
        font-family: 'Poppins', sans-serif;
        font-weight: 500;
        font-size: 1.2rem;
        line-height: 1.2rem;
        color: rgba(104, 113, 137, 1);
        max-width: 40rem;
        margin: 0;
      }
    }

    .imgs {
      width: 40%;
      align-items: center;
      justify-items: center;
      // border: 2px solid red;
      display: flex;
      // padding-right: 2rem;

      .hunk {
        width: 20rem;
        height: 11rem;
        position: relative;
        right: 15rem;
      }

      .lookdia {
        width: 2rem;
        height: 2rem;
        position: relative;
        right: 36rem;
        top: 5rem;
      }

      .tsrokes {
        width: 4rem;
        height: 4rem;
        position: relative;
        bottom: 4rem;
        left: 6rem;
      }

      .stuffs {
        width: 20rem;
        height: 8rem;
        position: relative;
        // left: 1rem;
        right: 2rem;
        bottom: 4.5rem;
        z-index: 10;
      }

      .csp {
        width: 12.5rem;
        height: 3.5rem;
        position: relative;
        right: 25rem;
        top: 3.5rem;
      }
    }
  }

  .spend {
    width: 100%;
    height: 30rem;
    background-color: rgba(66, 36, 126, 1);
    margin-top: 5rem;
    // border: 2px solid red;
    display: flex;
    justify-self: center;

    .img {
      // border: 2px solid blue;
      width: 50%;
      height: 100%;
      justify-items: right;

      .womholdcard {
        width: 25rem;
        height: auto;
        border-radius: 12px;
        position: relative;
        top: 13rem;
      }
    }

    .text {
      // border: 2px solid green;
      height: 100%;
      width: 50%;
      padding: 3rem;
      display: flex;
      flex-direction: column;
      justify-content: center;
    }

    h1 {
      font-family: 'Poppins', sans-serif;
      font-weight: 600;
      font-size: 2.5rem;
      max-width: 40rem;
      margin: 0 0 1rem 0;
      color: rgba(255, 0, 105, 1);
    }

    p {
      font-family: 'Poppins', sans-serif;
      font-weight: 500;
      font-size: 1.2rem;
      line-height: 1.5rem;
      color: rgba(255, 255, 255, 1);
      max-width: 40rem;
      margin: 0;

      span {
        color: rgba(255, 0, 91, 1);
      }
    }
  }

  .perc {
    width: 80%;
    justify-self: center;
    height: 20rem;
    // border: 2px solid red;
    background-color: rgba(229, 254, 252, 1);
    margin-top: 5rem;
    border-radius: 15px;
    display: flex;
    margin-top: 10rem;

    .img {
      // border: 2px solid blue;
      width: 50%;
      height: 100%;
      justify-items: center;

      .telep {
        width: 50%;
        height: auto;
        position: relative;
        bottom: 4rem;
      }
    }

    .text {
      // border: 2px solid green;
      height: 100%;
      width: 50%;
      padding: 3rem;
      display: flex;
      flex-direction: column;
      justify-content: center;

      h1 {
        font-family: 'Poppins', sans-serif;
        font-weight: 600;
        font-size: 2.5rem;
        max-width: 40rem;
        margin: 0 0 1rem 0;
        color: #2e1661;
      }

      p {
        font-family: 'Poppins', sans-serif;
        font-weight: 500;
        font-size: 1.2rem;
        line-height: 1.5rem;
        color: rgba(104, 113, 137, 1);
        max-width: 40rem;
        margin: 0;
      }
    }
  }

  .faq {
    width: 80%;
    height: 28rem;
    background-color: rgba(255, 229, 240, 1);
    margin-top: 10rem;
    // border: 2px solid red;
    display: flex;
    flex-direction: column;
    justify-self: center;
    border-radius: 15px;
    text-align: center;
    justify-content: center;
    padding: 4rem;

    h1 {
      font-family: 'Poppins', sans-serif;
      font-weight: 600;
      font-size: 2.5rem;
      // max-width: 40rem;
      margin: 0 0 1rem 0;
      color: #2e1661;
    }

    input[type="faqs"] {
      width: 70%;
      height: 4rem;
      border-radius: 8px;
      // border: 1px solid #ccc;
      padding: 0.5rem;
      font-size: 1rem;
      margin-left: 10rem;
      background-color: #fff;
      box-shadow: 0px 0px 10px 2px rgba(0, 0, 0, 0.1);
    }

    .btn {
      margin-top: 2rem;   
    }
  }

  .last {
    width: 100%;
    height: 25rem;
    background-color: #FFF7FA;
    margin-top: 5rem;
    justify-items: center;
    align-content: center;
    text-align: center;

    img {
      width: 8rem;
      height: auto;
      margin-top: 2rem;
    }

    h1 {
      font-family: 'Poppins', sans-serif;
      font-weight: 600;
      font-size: 2.5rem;
      max-width: 40rem;
      margin: 1rem 0 0 0;
      color: #2e1661;
    }

    .btn {
      margin-top: 2rem;   
      margin-bottom: 20rem;
    }
  }
}
</style>
