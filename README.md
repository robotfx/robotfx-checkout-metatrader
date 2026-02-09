<div class="post-body post-content">
<style>
    h1.post-title {display:none!important}
    .footersafety img {display:inline-block!important; width:100px!important; max-width:25%!important; margin:0 5px!important; border-radius:5px;}
    #payCardPaypalBtn b, #payCryptoBtn b, #payOthersBtn b, #payCardBtn b {display:none}
    @media screen and (max-width: 800px){
        #payCardPaypalBtn span, #payCryptoBtn span, #payOthersBtn span, #payCardBtn span {display:none}
        #payCardPaypalBtn b, #payCryptoBtn b, #payOthersBtn b, #payCardBtn b {display:inline-block;}
      #payWithWiseBtn {max-width:200px; margin:0 auto; max-height:140px}
    }
    #customerNote {width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box; resize: vertical; height:36px; transition: height 0.3s ease-in-out; line-height: 1.5; overflow: hidden;}
    #customerNote:focus {height: 72px; overflow: auto;}
    .cart-item {display:flex; align-items:center; border-bottom:1px solid #eee; padding:15px 0; flex-wrap:wrap; gap:15px;}
    .cart-item img {width:100px; height:100px; object-fit:cover; border-radius:5px; flex-shrink:0;}
    .cart-item-details {flex:1; min-width:200px;}
    .cart-item-quantity {width:40px; padding:5px 5px 5px 15px; text-align:center; border: 1px solid #dddddd;}
    .cart-item-remove {color:red; cursor:pointer; font-family: 'Oswald';}
    #cartSummary {padding:15px; background:#f9f9f9; border-radius:5px; text-align:right;}
</style>
<div class="checkout-container" style="border-radius: 8px; border: 1px solid rgb(221, 221, 221); box-shadow: rgba(0, 0, 0, 0.1) 0px 2px 4px; font-family: Arial, sans-serif; margin: 20px auto; max-width: 600px; padding: 20px 15px;">
<h2 style="color: #333333; margin-bottom: 30px; text-align: center;">Your Cart</h2>
<div id="cartEmptyMessage" style="text-align:center; font-size:1.1em; color:#666; display:none;">
<p>Your cart is empty.</p>
<a href="/" style="color:#007bff; text-decoration:none;">← Continue Shopping</a>
</div>
<div style="margin-bottom:5px; text-align:center;">
<input id="couponCode" placeholder="Have a coupon code?" style="border-radius:4px; border:1px solid #ccc; box-sizing:border-box; margin-right:10px; max-width:200px; padding:10px; width:calc(100% - 120px);" type="text"/>
<button id="applyCouponBtn" style="background-color:#324f53; border-radius:4px; border:none; color:white; cursor:pointer; font-size:1em; padding:10px 15px;">Apply</button>
<div id="couponMessage" style="color:red; font-size:0.9em; margin-top:5px;"></div>
</div>
<div id="cartItemsContainer"></div>
<div id="cartSummary" style="display:none;">
<p style="margin:5px 0;">Subtotal: $<span id="subtotal">0.00</span></p>
<p id="discountLine" style="display:none; color:green; margin:5px 0;">Discount applied: -$<span id="discountAmount">0.00</span></p>
<p style="font-size:1.2em; margin:10px 0;"><strong>Total: $<span id="cartTotal">0.00</span></strong></p>
<span id="clearCartBtn" style="color:#dc3545; cursor:pointer; font-family: Oswald, sans-serif;">Empty Cart</span>
</div>
<div class="payment-method-selection" style="margin:15px 0 25px; text-align:center; display:flex; justify-content:center; flex-wrap:wrap; gap:10px;">
<button id="payCardBtn" style="background-color:#007BFF; border-radius:5px; border:none; color:white; cursor:pointer; font-family:Oswald; font-size:1.1em; padding:12px 24px; min-width:120px;">
        CARD
    </button>
<button id="payCardPaypalBtn" style="background-color:#007BFF; border-radius:5px; border:none; color:white; cursor:pointer; font-family:Oswald; font-size:1.1em; padding:12px 20px; min-width:120px;">
<span>PAYPAL</span><b>
<svg fill="rgba(255,255,255,1)" height="24" viewbox="0 0 24 24" width="24" xmlns="http://www.w3.org/2000/svg"><path d="M3.00488 2.99979H21.0049C21.5572 2.99979 22.0049 3.4475 22.0049 3.99979V19.9998C22.0049 20.5521 21.5572 20.9998 21.0049 20.9998H3.00488C2.4526 20.9998 2.00488 20.5521 2.00488 19.9998V3.99979C2.00488 3.4475 2.4526 2.99979 3.00488 2.99979ZM20.0049 10.9998H4.00488V18.9998H20.0049V10.9998ZM20.0049 8.99979V4.99979H4.00488V8.99979H20.0049ZM14.0049 14.9998H18.0049V16.9998H14.0049V14.9998Z"></path></svg>
<svg fill="rgba(255,255,255,1)" height="24" viewbox="0 0 24 24" width="24" xmlns="http://www.w3.org/2000/svg"><path d="M8.49626 20.6667H10.0474L10.5852 17.2912C10.8012 15.93 11.9747 14.9253 13.3545 14.9253H13.8545C16.5322 14.9253 17.915 13.9421 18.4055 11.4224C18.6134 10.3564 18.5222 9.69183 18.2339 9.32047C17.0272 12.3744 14.4449 13.4793 11.2725 13.4793H10.3878C10.004 13.4793 9.59454 13.6889 9.53611 14.0602L8.49626 20.6667ZM3.55247 20.3733C3.21381 20.3733 2.95514 20.0713 3.00781 19.736L5.68247 2.776C5.75314 2.32933 6.13847 2 6.59047 2H13.0138C15.2265 2 16.9558 2.46733 17.9131 3.558C18.783 4.54853 19.0364 5.64237 18.7846 7.25001C19.1438 7.44133 19.4518 7.67467 19.6998 7.956C20.5185 8.88867 20.6785 10.216 20.3685 11.8053C19.6278 15.6107 17.0925 16.9253 13.8545 16.9253H13.3545C12.9591 16.9253 12.6225 17.214 12.5605 17.6047L11.8578 21.988C11.7958 22.3787 11.4591 22.6667 11.0638 22.6667H6.72114C6.42447 22.6667 6.19781 22.402 6.24381 22.1093L6.51781 20.3733H3.55247ZM10.3878 11.4793H11.2725C14.462 11.4793 16.1671 10.2667 16.7549 7.2501C16.7744 7.14856 16.7919 7.04727 16.8086 6.94101C16.9746 5.88187 16.8586 5.38808 16.4104 4.87773C15.9451 4.34763 14.8073 4 13.0138 4H7.51416L5.24742 18.3733H6.80845L7.53821 13.7452L7.54562 13.7463C7.84632 12.4296 9.0169 11.4793 10.3878 11.4793Z"></path></svg>
</b>
</button>
<button id="payCryptoBtn" style="background-color:#007BFF; border-radius:5px; border:none; color:white; cursor:pointer; font-family:Oswald; font-size:1.1em; padding:12px 20px; min-width:120px;">
<span>CRYPTO</span><b>
<svg fill="rgba(255,255,255,1)" height="24" viewbox="0 0 24 24" width="24" xmlns="http://www.w3.org/2000/svg"><path d="M20 12C20 7.58172 16.4183 4 12 4C7.58172 4 4 7.58172 4 12C4 16.4183 7.58172 20 12 20C16.4183 20 20 16.4183 20 12ZM22 12C22 17.5228 17.5228 22 12 22C6.47715 22 2 17.5228 2 12C2 6.47715 6.47715 2 12 2C17.5228 2 22 6.47715 22 12ZM16.7055 10.564C16.5323 11.6168 15.9806 12.1314 15.235 12.313C16.2271 12.8683 16.7046 13.7112 16.1938 15.1897C15.5586 17.044 14.1367 17.2122 12.2533 16.853L11.7684 18.81L10.6741 18.5388L11.159 16.5818C10.8606 16.5023 10.5571 16.4442 10.2602 16.359L9.77531 18.3161L8.683 18.0454L9.16786 16.0883L6.99194 15.4957L7.53278 14.1119C7.53278 14.1119 8.35407 14.3378 8.34133 14.3236C8.64595 14.3977 8.79489 14.1849 8.85591 14.0359L9.63237 10.8985L10.1975 8.66859C10.2219 8.42756 10.1464 8.11223 9.7013 7.99226C9.7316 7.97451 8.90007 7.7937 8.90007 7.7937L9.2241 6.48228L11.4667 7.03806L11.9416 5.12109L13.0714 5.40109L12.5965 7.31806C12.8882 7.38151 13.1711 7.45862 13.4625 7.53269L13.9374 5.61571L15.0367 5.88814L14.5493 7.85537C15.9358 8.36407 16.9345 9.11777 16.7055 10.564ZM11.6062 10.9543C12.2632 11.1517 14.2111 11.7371 14.5393 10.4337C14.8448 9.19469 13.1568 8.81617 12.3726 8.64033C12.2802 8.61959 12.2003 8.60168 12.1377 8.5855L11.5514 10.9378L11.6062 10.9543ZM10.5917 14.7743L10.6869 14.8025C11.4963 15.0433 13.793 15.7264 14.1045 14.4327C14.4254 13.1868 12.3607 12.7016 11.4363 12.4844C11.335 12.4606 11.2473 12.44 11.1781 12.422L10.5917 14.7743Z"></path></svg>
<svg fill="rgba(255,255,255,1)" height="24" viewbox="0 0 24 24" width="24" xmlns="http://www.w3.org/2000/svg"><path d="M8.1488 15.3042L12 20.5996L15.8513 15.3042L12 17.6742L8.1488 15.3042ZM17.1374 12.1643L12 3.81608L6.86261 12.1643L12 15.3258L17.1374 12.1643ZM4 13L12 0L20 13L12.0001 24L4 13Z"></path></svg>
</b>
</button>
<button id="payOthersBtn" style="background-color:#007BFF; border-radius:5px; border:none; color:white; cursor:pointer; font-family:Oswald; font-size:1.1em; padding:12px 20px; min-width:120px;">
<span>other</span><b>
<svg fill="rgba(255,255,255,1)" height="24" viewbox="0 0 24 24" width="24" xmlns="http://www.w3.org/2000/svg"><path d="M5 10C3.9 10 3 10.9 3 12C3 13.1 3.9 14 5 14C6.1 14 7 13.1 7 12C7 10.9 6.1 10 5 10ZM19 10C17.9 10 17 10.9 17 12C17 13.1 17.9 14 19 14C20.1 14 21 13.1 21 12C21 10.9 20.1 10 19 10ZM12 10C10.9 10 10 10.9 10 12C10 13.1 10.9 14 12 14C13.1 14 14 13.1 14 12C14 10.9 13.1 10 12 10Z"></path></svg>
</b>
</button>
</div>
<div id="paypal-buttons-container" style="margin-top:20px; text-align:center; display:none;">
<div style="margin-top:15px; padding:0 20px; text-align:left;">
<label style="color:#555555; display:block; margin-bottom:5px;">Additional Notes</label>
<textarea id="customerNote" maxlength="125" rows="2">MetaTrader version (MT4/MT5), live account numbers, email address...</textarea>
</div>
<div id="paypal-button-container-placeholder" style="margin:0 10px; min-height:100px;">Loading PayPal buttons...</div>
</div>
<div id="wise-options-container" style="border-radius:5px; border:1px dashed rgb(204,204,204); margin-top:20px; padding:20px; text-align:center; display:block;">
<button id="payWithWiseBtn" style="background: url('https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh6yjYz0dDxEP5Ei07Xs4G4EuM31WSxglNv6FNVgbdgHqW8RjqeXyyZt4WYkqxGvzDDNjapnLid1L97SNU4rWO5y5as_xnsP9ZFhfYMwLGQN5DUl5-0Bj-AlmOqRHErd5RTtWPogdDBil03KPwzOKMnThO_mJJBCfkYn3_JYSKRO2wzg32hzYAoqoc1MEP6/w400-h279-rw-e90/card.png') no-repeat; background-size: 100% 100%; border:none; border-radius:30px; color:white; font-family:Oswald; font-size:1.3em; padding:16px 40px; cursor:pointer; box-shadow:0 4px 8px rgba(0,0,0,0.15); width: 400px; height: 279px;">
</button>
<p style="margin-top:20px; font-size:0.9em; color:#666;">
        You will be redirected to Wise to complete the payment securely. Wise accepts card payments, iPay, Gpay and direct Wise transfers.
    </p>
</div>
<div id="crypto-options-container" style="border-radius:5px; border:1px dashed rgb(204,204,204); margin-top:20px; padding:20px; text-align:center;">
<div id="cryptoCartSummary" style="margin-bottom:20px; font-size:0.9em; text-align:left; background:#f9f9f9; padding:10px; border-radius:4px; display:none;"></div>
<div class="crypto-sub-selection" style="margin-bottom:15px;">
<button class="crypto-sub-btn" id="cryptoBtnBTC" style="background-color:#f7931a; border-radius:3px; border:none; color:white; cursor:pointer; font-size:0.9em; margin-right:5px; padding:8px 15px;">BTC</button>
<button class="crypto-sub-btn" id="cryptoBtnBCH" style="background-color:#8cc351; border-radius:3px; border:none; color:white; cursor:pointer; font-size:0.9em; margin-right:5px; padding:8px 15px;">BCH</button>
<button class="crypto-sub-btn" id="cryptoBtnETH" style="background-color:#627eea; border-radius:3px; border:none; color:white; cursor:pointer; font-size:0.9em; margin-right:5px; padding:8px 15px;">ETH</button>
<button class="crypto-sub-btn" id="cryptoBtnNOW" style="background-color:#2c3e50; border-radius:3px; border:none; color:white; cursor:pointer; font-size:0.9em; margin-right:5px; padding:8px 15px;">MORE</button>
</div>
<div id="crypto-wallet-display">
<div class="crypto-option" id="crypto-btc" style="text-align:center;">
<p style="font-weight:bold; margin-bottom:10px;">Bitcoin (BTC) Address:</p>
<p style="color:#333333; font-size:0.9em; margin-bottom:15px; word-break:break-all;">
<b id="btcAddress">12Zk1bRJ3Bx586B3KTNabvqtjpgtEmZjF5</b>
<button class="copy-address-btn" data-target="btcAddress" style="background-color:#eeeeee; border-radius:3px; border:1px solid rgb(204,204,204); cursor:pointer; font-size:0.8em; margin-left:10px; padding:5px 10px;">Copy</button>
</p>
<div class="separator" style="clear:both; margin-bottom:15px;">
<img alt="Bitcoin QR Code" height="200" loading="lazy" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjAbaC1invQ0h0OEOU9I_xt801n93_4qnySYWNHHbo78OUiw1f0dFkjjYsWoB1d1v5eUXfEqDGWUvvi703aUGoDzVE3KkntKZb_BEgO7eVKiYm5WJIlqv32i12811RQ0vRYySgWAMYAXW8GYSUSTDWuvzlitFbTiVJYS9l4zpnCcLjCThI6ZZX8H0_g8w4/s320-e365-rw/btc.jpg" width="200"/>
</div>
</div>
<div class="crypto-option" id="crypto-bch" style="display:none; text-align:center;">
<p style="font-weight:bold; margin-bottom:10px;">Bitcoin Cash (BCH) Address:</p>
<p style="color:#333333; font-size:0.9em; margin-bottom:15px; word-break:break-all;">
<b id="bchAddress">qrht5fz2y847s9r0c0kqqqjr5xvuankw5vjp5ml7dk</b>
<button class="copy-address-btn" data-target="bchAddress" style="background-color:#eeeeee; border-radius:3px; border:1px solid rgb(204,204,204); cursor:pointer; font-size:0.8em; margin-left:10px; padding:5px 10px;">Copy</button>
</p>
<div class="separator" style="clear:both; margin-bottom:15px;">
<img alt="Bitcoin Cash QR Code" height="200" loading="lazy" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgpWgQ7F9RgL_Rw47aWBf4r9K6cAH7oLGzFh4r_GJBAgJQeGGU8jxMRwll1aNFcsfBYwrawGzFdh7Y0-1dORzioA6yh3gtuVZ98B11YrVKB8YLH6Qls4Ab7uPOXto98PwKMHVaQXXaATShwx9W_ZwAnKYfqsQy4_moQKgV2I-JQaG8aJiPcMwwfc7N_AA/s300-e365-rw/btcash.webp" width="200"/>
</div>
</div>
<div class="crypto-option" id="crypto-eth" style="display:none; text-align:center;">
<p style="font-weight:bold; margin-bottom:10px;">Ethereum (ETH) Address:</p>
<p style="color:#333333; font-size:0.9em; margin-bottom:15px; word-break:break-all;">
<b id="ethAddress">0xF5FF48CD2304298a4552cdF0f29F7a0AF330cDe0</b>
<button class="copy-address-btn" data-target="ethAddress" style="background-color:#eeeeee; border-radius:3px; border:1px solid rgb(204,204,204); cursor:pointer; font-size:0.8em; margin-left:10px; padding:5px 10px;">Copy</button>
</p>
<div class="separator" style="clear:both; margin-bottom:15px;">
<img alt="Ethereum QR Code" height="200" loading="lazy" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjXIgbyemQ0vn-Mo9vd1XdK6u1akyn6JDudUlO1u233eMOTMFEYHG3Vk9qSNDih2hUOFLVdHAVFf4on05ILPFeZshyLSAAUB8AAsuNgJjMwjYe7SikyAcKaOCymiSoXrhZ23eGknMLNQyQ1EWwRvihiHIs21KE8HAN92tohlKV0_uuPohm6Ae8j6GNPLQ/s300-e365-rw/ethereum.webp" width="200"/>
</div>
</div>
<div class="crypto-option" id="crypto-now" style="display:none; text-align:center;">
<p style="font-weight:bold; margin-bottom:10px;">
                    Pay with any Cryptocurrency (enter
                    <span id="cryptoPromptTotal" style="color: #007bff;">$0.00</span>
                    in the USD field below):
                </p>
<div id="nowpayments-container" style="margin:20px auto; max-width:346px;overflow: hidden;">
<iframe frameborder="0" height="623" loading="lazy" scrolling="no" src="https://nowpayments.io/embeds/donation-widget?api_key=d87ae807-07f3-49a9-8b6f-b20f5507b376" style="overflow-y: hidden; margin-top: -70px;" width="346">Widget not loading. <a href="https://nowpayments.io/donation/robotfxorg" rel="noopener noreferrer" style="color:#007bff; text-decoration:underline;" target="_blank">Click to open in new tab.</a></iframe>
</div>
<em style="color:#4e4e4e; display:block; font-size:0.8em; margin-top:20px; text-align:left;">
                    Supports Bitcoin, Ethereum, USDT, and 100+ other coins. Amount will be calculated automatically based on current total.
                </em>
</div>
</div>
</div>
<div id="email-form-container" style="border-radius:5px; border:1px dashed rgb(204,204,204); display:none; margin-top:20px; padding:20px; text-align:center;">
<div id="othersCartSummary" style="margin-bottom:20px; font-size:0.9em; text-align:left; background:#f9f9f9; padding:10px; border-radius:4px; display:none;"></div>
<h4 style="color:#333333; margin-top:0;">Contact Us for Other Payment Methods</h4>
<div style="margin-bottom:15px; text-align:left;">
<label style="color:#555555; display:block; font-weight:bold; margin-bottom:5px;">I want to pay by:</label>
<select id="emailSubject" required="" style="border-radius:4px; border:1px solid rgb(204,204,204); box-sizing:border-box; padding:10px; width:100%;">
<option disabled="" selected="" value="">Select a payment method</option>
<option value="I want to pay by bank transfer">Bank Transfer</option>
<option value="I want to pay by Western Union">Western Union</option>
<option value="I want to pay by MoneyGram">MoneyGram</option>
</select>
</div>
<div style="margin-bottom:20px; text-align:left;">
<label style="color:#555555; display:block; font-weight:bold; margin-bottom:5px;">Additional details:</label>
<textarea id="emailMessage" maxlength="1000" minlength="10" required="" rows="4" style="border-radius:4px; border:1px solid rgb(204,204,204); box-sizing:border-box; padding:10px; resize:vertical; width:100%;"></textarea>
</div>
<div style="margin-bottom:20px; text-align:left;">
<label style="color:#555555; display:block; font-weight:bold; margin-bottom:5px;">
<span id="captchaQuestion">What is X + Y?</span> <input id="captchaAnswer" style="border-radius:4px; border:1px solid rgb(204,204,204); box-sizing:border-box; padding:10px; width:200px;" type="text"/>
</label>
<div id="captchaError" style="color:red; display:none; font-size:0.85em; margin-top:5px;">Incorrect answer. Please try again.</div>
</div>
<button disabled="" id="sendEmailBtn" style="background-color:#28a745; border-radius:5px; border:none; color:white; cursor:not-allowed; font-size:1.1em; opacity:0.6; padding:12px 25px; width:unset; min-height:unset;">
            Send Email
        </button>
</div>
<div class="back-link" style="margin-top:20px; text-align:center;">
<a href="/" style="color:#007bff; font-size:0.9em; text-decoration:none;" target="_blank">← Continue Shopping</a>
</div>
<div class="footersafety" style="margin:5px auto; padding-top:20px; text-align:center; width:100%;">
<img alt="Money Back" height="44" loading="lazy" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjcB3wBIcofc3HgNeejNCW1MASZHcgKXIFq7fjvLQvZCTUQGfsVYyM8fpIBtHngcSSr9mvN0QDnFoEXYRxY_yrLkXIw3rhbyhOA3grmMdZWV9wt-kos3uSFudB6Jf3oe6ScFe8Ja6PdGKevB4l7p6LU9CWN9P1dRb6NnCEl6ggSdKGDugbTnrwbVSd93g/s100-e90-rw/money-back-guarantee-trust-badge.png" title="Money Back" width="100"/>
<img alt="Safe Checkout" height="44" loading="lazy" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjgQVJEhUkIicmUAy_38eo4YEZcHeoOEsuXHKAAd5j1IngNt56Gdxp0Zg85B4I7K4hzu58HNmOHu9rC0Hvmh18bpnavZUXLSkMuAKYwW7TAuZv1MivXTuHr22trPhWTEvRnfA1LhRHCrmUze2ghsBH6pi5lM9ldni3MGgWrP4dlsrO4wgvG32jInrB4hw/s100-e90-rw/guaranteed-safe-checkout.png" title="Safe Checkout" width="100"/>
<img alt="Satisfaction Guarantee" height="44" loading="lazy" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiAu-U7tlwTJmART6XGLDbd4Ct2wvac2rDH__GkS7VwNcxjX8iO7amuEszTa7wrKctq2zr0fLuD9Z_sG65kaPCL408RiraiNXuIzyDsU6cgmRqUL9_b4_Jpf6hau3dOo9tSjjYTerNzP-kcl1hpDL9kMTatHal6sO5rDg7fU8mDSI2s-kOgHjCh46G9Gg/s100-e90-rw/satisisfaction-guaranteed-free-website-trust-badges.png" title="Satisfaction Guarantee" width="100"/>
</div>
<div style="font-size:14px; margin-top:20px;"><span onclick="alert('If you want to purchase you must agree with the TOS');" style="color:#324f53; cursor:pointer; font-size:20px; font-weight:bold;" title="You must agree with the RobotFX TOS"> ☑ </span> I agree to the <a href="/p/terms-of-service.html" target="_blank" title="Terms of Service">Terms of Service</a> and understand the product's features and limitations.</div>
</div>




</div>