<template>
    <div>
        <footer>
            <!-- <p>© 2024 Fintech Inc. All rights reserved.</p> -->
             <div class="top">
             <div class="one">
                <h2>Davida</h2>
                <select name="country" id="country" disabled>
                    <option value="Nigeria">Nigeria</option>
                </select>
                <h3>
                    contact
                </h3>
                <p>
                    support@getdavida.co
                </p>
                <p>
                    02013301808
                </p>
             </div>
             <div class="two">
                <h3>
                    Features
                </h3>
                <p>Carbon account</p>
                <p>Payments</p>
                <p>Cards</p>
                <p>Carbon Circles</p>
                <p>Investments</p>
                <p>Credit report</p>
                <p>Loans</p>
             </div>
             <div class="three">
                <h3>
                    Company
                </h3>
                <p>About us</p>
                <p>Careers</p>
                <p>Blog</p>
             </div>
             <div class="four">
                <h3>
                    Help
                </h3>
                <p>FAQ</p>
                <p>Knowledge base</p>
                <p>Contact</p>
                <p>Community</p>
             </div>
             <div class="five">
                <h3>Legal</h3>
                <p>Privacy policy</p>
                <p>Terms & Conditions</p>
                <p>Whistleblowing</p>
             </div>
             </div>

             <div class="bottom">
             <div class="bottomone">
                <div class="bigpics">
                <img :src="appstore" alt="App Store">
                <img :src="googleplay" alt="Google Play">
                </div>
                <div class="smallerpics">
                    <img :src="facebook" alt="Facebook">
                    <img :src="twitter" alt="Twitter">
                    <img :src="insta" alt="Instagram">
                    <img :src="youtube" alt="YouTube">
                    <img :src="linkedin" alt="LinkedIn">
                    <img :src="dontknow" alt="Unknown">
                </div>
             </div>
             <div class="bottomtwo">
                <p>©2026 Carbon is a financial service provided by Carbon Microfinance Bank (RC 1642222), licensed and regulated by the Central Bank of Nigeria (CBN). We empower individuals with credit, simple payments solutions, high-yield investment opportunities, and easy-to-use tools for personal financial management. We are a global company of over 90 employees with a presence in Nigeria.<br><br>

Registered address: Plot 642C Akin Adesola St. Lagos 101233 Nigeria 🇳🇬</p>
             </div>
             </div>
        </footer>
    </div>
</template>

<script>
    import appstore from '@/assets/appstore.png'
    import googleplay from '@/assets/googleplay.png'
    import facebook from '@/assets/facebook.png'
    import twitter from '@/assets/twitter.png'
    import insta from '@/assets/insta.png'
    import youtube from '@/assets/youtube.png'
    import linkedin from '@/assets/linkedin.png'
    import dontknow from '@/assets/dontknow.png'

    export default {
        data() {
            return {
                appstore: appstore,
                googleplay: googleplay,
                facebook: facebook,
                twitter: twitter,
                insta: insta,
                youtube: youtube,
                linkedin: linkedin,
                dontknow: dontknow
            }
        }
    }
</script>

<style lang="scss" scoped>
    footer {
        height: 38.5rem;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        background-color: #2E1661;
        color: white;
        font-family: 'Poppins', sans-serif;
        font-weight: 500;
        padding: 0, 0, 5rem, 0;

        .top {
            width: 80%;
            height: 25rem;
            display: flex;
            justify-content: space-between;
            align-items: center;

            .one, .two, .three, .four, .five {
                width: 12rem;
                height: 15rem;
                // background-color: #3E1E7F;
                // border-radius: 1rem;
                // border: 2px solid white;
            }

            .one {
                display: flex;
                flex-direction: column;
                justify-content: center;
                // align-items: center;
                gap: 1rem;

                h2 {
                    font-size: 2rem;
                    font-weight: 700;
                }

                select {
                    width: 8rem;
                    height: 3rem;
                    // border-radius: 0.5rem;
                    font-family: 'Poppins', sans-serif;
                    font-weight: 500;
                    padding-left: 0.5rem;
                    border: 1px solid white;
                }
            }

            .two {
                display: flex;
                flex-direction: column;
                justify-content: center;
                // align-items: center;
                gap: 0.5rem;

                h3 {
                    color: #BB8AFA;
                }
                p {
                    font-size: 0.8rem;
                    font-weight: 400;
                }
            }
            .three, .four, .five {
                display: flex;
                flex-direction: column;
                // justify-content: center;
                // align-items: center;
                gap: 0.5rem;
                padding-top: 1rem;

                h3 {
                    color: #BB8AFA;
                }
                p {
                    font-size: 0.8rem;
                    font-weight: 400;
                }
            }
        }

        .bottom {
            width: 80%;
            height: 8rem;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            align-items: center;
            margin-top: 2rem;
            gap: 2rem;

            .bottomone, .bottomtwo {
                width: 100%;
                height: 15rem;
                // background-color: #3E1E7F;
                // border-radius: 1rem;
                // border: 2px solid white;
            }

            .bottomone {
                display: flex;
                justify-content: center;
                align-items: center;
                // gap: 1rem;

                .bigpics {
                    width: 30rem;
                    height: auto;
                    display: flex;
                    // justify-content: space-between;
                    align-items: center;
                    // border: 2px solid white;
                    gap: 2rem;


                    img {
                        width: 5rem;
                        height: auto;
                    }
                }
                
                .smallerpics {
                    width: 45rem;
                    height: auto;
                    display: flex;
                    justify-content: space-between;
                    align-items: center;
                    margin-left: 5rem;
                    // border: 2px solid white;

                    img {
                        width: 1.2rem;
                        height: auto;
                    }
                }
            }

            .bottomtwo {
                p {
                    font-size: 0.6rem;
                    font-weight: 400;
                    line-height: 0.8rem;
                }
            }
        }
    }
</style>