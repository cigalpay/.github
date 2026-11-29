<div align="center">

# CigalPay

**Crypto payments for your app, SaaS or website.**
Price in USD or EUR, let your customers pay in BTC, ETH, USDT, SOL and more, and get notified the moment it's paid.

[Website](https://cigalpay.com) · [Developer docs](https://cigalpay.com/developers) · [Create an account](https://merchant.cigalpay.com/signup)

</div>

## Official SDKs and plugins

| For | Install | Package | Source |
| --- | --- | --- | --- |
| Node.js 18+ | `npm install cigalpay-js-sdk` | [npm](https://www.npmjs.com/package/cigalpay-js-sdk) | [cigalpay-js-sdk](https://github.com/cigalpay/cigalpay-js-sdk) |
| PHP 7.4+ | `composer require cigalpay/cigalpay-php-sdk` | [Packagist](https://packagist.org/packages/cigalpay/cigalpay-php-sdk) | [cigalpay-php-sdk](https://github.com/cigalpay/cigalpay-php-sdk) |
| WooCommerce 8+ | Search **CigalPay** in **Plugins → Add New Plugin** | [WordPress.org](https://wordpress.org/plugins/cigalpay-for-woocommerce/) | [cigalpay-woocommerce](https://github.com/cigalpay/cigalpay-woocommerce) |
| Easy Digital Downloads 3.1+ | Search **CigalPay for Easy Digital Downloads** in **Plugins → Add New Plugin** | [WordPress.org](https://wordpress.org/plugins/cigalpay-for-easy-digital-downloads/) | [cigalpay-edd](https://github.com/cigalpay/cigalpay-edd) |
| PrestaShop 8 and 9 | Upload the zip in **Modules → Module Manager** | [Download](https://github.com/cigalpay/cigalpay-prestashop/releases/latest/download/cigalpay.zip) | [cigalpay-prestashop](https://github.com/cigalpay/cigalpay-prestashop) |
| OpenCart 4 and 3 | Upload the zip in **Extensions → Installer** | [Download](https://github.com/cigalpay/cigalpay-opencart/releases/latest) | [cigalpay-opencart](https://github.com/cigalpay/cigalpay-opencart) |
| WHMCS 8 and 9 | Unzip at your WHMCS root, then **System Settings → Payment Gateways** | [WHMCS Marketplace](https://marketplace.whmcs.com/product/9294-cigalpay-crypto-payments-bitcoin-usdt-ethereum) | [cigalpay-whmcs](https://github.com/cigalpay/cigalpay-whmcs) |
| n8n | Nodes panel → search **CigalPay** → **Install node** (verified node) | [npm](https://www.npmjs.com/package/n8n-nodes-cigalpay) | [n8n-nodes-cigalpay](https://github.com/cigalpay/n8n-nodes-cigalpay) |
| AI assistants and agents (MCP) | `npx -y cigalpay-mcp`, or remote: `https://mcp.cigalpay.com/mcp` | [npm](https://www.npmjs.com/package/cigalpay-mcp) | [cigalpay-mcp](https://github.com/cigalpay/cigalpay-mcp) |
| Telegram shop bot (example) | `git clone https://github.com/cigalpay/cigalpay-telegram-bot-example.git` | [Guide](https://cigalpay.com/blog/accept-crypto-payments-telegram-bot) | [cigalpay-telegram-bot-example](https://github.com/cigalpay/cigalpay-telegram-bot-example) |

## Accept a payment in a few lines

```js
import CigalPay from 'cigalpay-js-sdk';

const cigalpay = new CigalPay({ accountId: process.env.CIGALPAY_ACCOUNT_ID });

const { chargeLink } = await cigalpay.createCheckout({
  amount: 49.9,
  currency: 'USD',
  orderId: '1042',
  description: 'Pro plan - 1 month',
  returnUrl: 'https://example.com/thanks',          // use your own server's URLs:
  notifyUrl: 'https://example.com/cigalpay/webhook', // example.com is refused
});
// send the customer to chargeLink
```

Payment updates reach your `notifyUrl` signed with HMAC-SHA512. Check them with `CigalPay.verifyWebhook()`. See [Verify notifications](https://cigalpay.com/developers#verify-notifications).

## Why CigalPay

- **Hosted checkout:** your customer picks the coin, and the amount stays locked in USD or EUR.
- **Many coins:** BTC, ETH, USDT, SOL, LTC, DOGE, BCH, MATIC and more.
- **Signed notifications:** know when an order is paid, with no polling.
- **REST APIs with OpenAPI 3.1 specs:** [Core API](https://core-api.cigalpay.com/docs), [Coins API](https://coins-api.cigalpay.com/docs) and [Merchant API](https://merchant-api.cigalpay.com/docs) (refunds, white-label forwarding).

## Follow us

[YouTube](https://www.youtube.com/@cigalpay) · [Telegram](https://t.me/cigalpay) · [Instagram](https://www.instagram.com/cigalpay) · [TikTok](https://www.tiktok.com/@cigalpay) · [Facebook](https://www.facebook.com/cigalpay)

Questions? Email support@cigalpay.com.
