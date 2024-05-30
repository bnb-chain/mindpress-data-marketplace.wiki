## 1. Overview

[MindPress Data Marketplace](https://testnet-marketplace.mindpress.io) is a demo built on the BNB Smart Chain and BNB Greenfield storage chains. It uses the image trading scenario as an example to demonstrate the use of BNB Greenfield's latest release (V1.6&V1.7), such as cross-chain programmability, delegate upload, and sponsor-paid storage fees. With these features, developers can easily create a web3 decentralized trading platform based on the BNB Chain ecosystem with a great user experience and comprehensive functions such as storage, trading, and content permission management, thereby accelerating project development and marketing.


## 2. Features
As an image stock, sellers can upload and list photos for sale, while buyers can search for images they like, buy, and download the original files.

Seller



* **Upload objects (e.g. images) to BNB Greenfield:** Sellers can upload multiple images to BNB Greenfield at once under the BSC network.
* **List objects on the BNB Smart Chain:** Sellers can list their uploaded images for sale on the BSC network and begin selling download/view permissions to buyers to earn money.

Buyer



* **Search objects:** Buyers can search for objects by name and category ID to find what they want.
* **Buy objects:** Buyers can purchase objects and obtain download/view permission. 
* **Download objects:** Buyers can download/view their purchased objects.


## 3. Benefits after Greenfield V1.6&1.7 updates


<table>
  <tr>
   <td><strong>#</strong>
   </td>
   <td><strong>Before</strong>
   </td>
   <td><strong>After</strong>
   </td>
   <td><strong>Related Greenfield Features</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Network Switch</strong>
   </td>
   <td>❌Users have to switch between BNB Greenfield and BNB Smart Chain to upload objects and make the trading operation.
   </td>
   <td>✅Users can finish all the operation on BSC network.
   </td>
   <td>
<ul>

<li><a href="https://github.com/bnb-chain/BEPs/pull/361">BEP-361: Streamline off-chain authentication on Greenfield</a>

<li><a href="https://github.com/bnb-chain/BEPs/pull/363">BEP-363: Improve Greenfield cross-chain programming capability</a>
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Payment Method</strong>
   </td>
   <td>❌Users have to pay the storage fee and download quota fee by themselves.
   </td>
   <td>✅The project can pay storage and download quota fees, allowing users to use its platform functions for free and lowering the user threshold, thereby expanding the number of users and facilitating promotion.
   </td>
   <td>
<ul>

<li><a href="https://github.com/bnb-chain/BEPs/pull/362">BEP-362: Greenfield Storage Fee Paymaster</a>
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Upload Objects</strong>
   </td>
   <td>❌Users must upload objects to DCellar before returning to MindPress to list them because the upload process is quite complex to embed in MindPress.
   </td>
   <td>✅Users can upload multiple large objects in MindPress at once without requiring a signature or incurring fees because the upload process is greatly simplified by the delegate upload feature.
   </td>
   <td>
<ul>

<li><a href="https://github.com/bnb-chain/BEPs/pull/364">BEP-364: Primary Storage Provider acts as the upload agent for object creation and update on Greenfield</a>
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>List Objects</strong>
   </td>
   <td>❌Users have to execute 2-3 transactions to complete the list workflow, which also requires switching networks back and forth.
   </td>
   <td>✅Users can list objects in 2 transactions without a network switch.
   </td>
   <td>
<ul>

<li><a href="https://github.com/bnb-chain/BEPs/pull/363">BEP-363: Improve Greenfield cross-chain programming capability</a>

<li><a href="https://github.com/bnb-chain/greenfield-cosmos-sdk/pull/417">Multiple add multi-message support for Greenfield cross-chain app</a>
</li>
</ul>
   </td>
  </tr>
</table>



## 4. Demo Video

TBA 


## 5. Environment Support



* BNB Smart Chain Testnet: [https://testnet-marketplace.mindpress.io](https://testnet-marketplace.mindpress.io) 
* BNB Smart Chain Mainnet: [https://mainnet-marketplace.mindpress.io](https://mainnet-marketplace.mindpress.io) 


## 6. Technical Design


### 6.1 Tech Stack



* 


### 6.2 Architecture Diagram



* 


### 6.3 Technical Considerations



* 


### 6.4 Upcoming Changes



* Delist objects
* List process optimization from 2 steps to 1 step


## 7. Getting Started

MindPress consists of three engineering projects:



* Frontend: [https://github.com/bnb-chain/mindpress-data-marketplace-frontend](https://github.com/bnb-chain/mindpress-data-marketplace-frontend) 
* Backend: 
* Smart Contracts: [https://github.com/bnb-chain/greenfield-data-marketplace-contracts/](https://github.com/bnb-chain/greenfield-data-marketplace-contracts/) 


## 8. Contributing

Thank you for considering using and contributing to MindPress! We welcome developers to utilize our open-source codebase and encourage collaboration to improve and extend its functionality. If you have any questions, feel free to reach out to us for assistance. Happy coding!


## 9. License

The library is licensed under the [GNU Lesser General Public License v3.0](https://www.gnu.org/licenses/lgpl-3.0.en.html), also included in our repository in the [LICENSE](https://github.com/bnb-chain/mindpress-data-marketplace/blob/main/LICENSE) file.


## 10. Disclaimer

The software and related documentation are under active development, all subject to potential future change without notification and not ready for production use. The code and security audit have not been fully completed and are not ready for any bug bounty. We advise you to be careful and experiment on the network at your own risk. Stay safe out there.
