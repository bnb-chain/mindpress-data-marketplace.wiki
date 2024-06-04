<h2>MindPress Data Marketplace</h2>


<h3>1. Overview</h3>


[MindPress Data Marketplace](https://testnet-marketplace.mindpress.io) is a demo built on the BNB Smart Chain and BNB Greenfield storage chains. It uses the image trading scenario as an example to demonstrate the use of BNB Greenfield's latest release (V1.6&V1.7), such as cross-chain programmability, delegate upload, and sponsor-paid storage fees. With these features, developers can easily create a web3 decentralized trading platform based on the BNB Chain ecosystem with a great user experience and comprehensive functions such as storage, trading, and content permission management, thereby accelerating project development and marketing.

<h3>2. Features</h3>


As an image stock, sellers can upload and list photos for sale, while buyers can search for images they like, buy, and download the original files.

_Seller_




* **Upload objects (e.g. images) to BNB Greenfield:** Sellers can upload multiple images to BNB Greenfield at once under the BSC network.
* **List objects on the BNB Smart Chain:** Sellers can list their uploaded images for sale on the BSC network and begin selling download/view permissions to buyers to earn money.

_Buyer_



* **Search objects:** Buyers can search for objects by name and category ID to find what they want.
* **Buy objects:** Buyers can purchase objects and obtain download/view permission. 
* **Download objects:** Buyers can download/view their purchased objects.

<h3>3. Benefits after Greenfield V1.6&1.7 updates</h3>



<table>
  <tr>
   <td><strong>#</strong>
   </td>
   <td><strong>Before</strong>
   </td>
   <td><strong>After</strong>
   </td>
   <td><strong>Code</strong>
   </td>
   <td><strong>Related Greenfield Features</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Network Switch</strong>
   </td>
   <td>❌Users have to switch between BNB Greenfield and BNB Smart Chain to upload objects and make the trading operation.
   </td>
   <td>✅Users can finish all the operations on BSC network.
   </td>
   <td><a href="https://github.com/bnb-chain/greenfield-cosmos-sdk/pull/417">https://github.com/bnb-chain/greenfield-cosmos-sdk/pull/417</a>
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
   <td><a href="https://github.com/bnb-chain/greenfield/pull/582">https://github.com/bnb-chain/greenfield/pull/582</a>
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
   <td><a href="https://github.com/bnb-chain/greenfield/pull/581">https://github.com/bnb-chain/greenfield/pull/581</a>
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
   <td><a href="https://github.com/bnb-chain/greenfield-contracts/pull/140">https://github.com/bnb-chain/greenfield-contracts/pull/140</a>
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


<h3>4. Demo Video</h3>


<h4>4.1 Buyer workflow</h4>



<table>
  <tr>
   <td><strong><em>Search and filter</em></strong>
   </td>

   <td>
<img src="images/image1.gif" width="" alt="alt_text" title="image_tooltip">

   </td>
  </tr>
  <tr>
   <td><strong><em>Buy Images</em></strong>
   </td>
   <td>
<img src="images/image2.gif" width="" alt="alt_text" title="image_tooltip">

   </td>
  </tr>
</table>


<h4>4.2 Seller Workflow</h4>



<table>
  <tr>
   <td><strong><em>Upload Images</em></strong>
   </td>
   <td>
<img src="images/image3.gif" width="" alt="alt_text" title="image_tooltip">

   </td>
  </tr>
  <tr>
   <td><strong><em>List Images</em></strong>
   </td>
   <td>
<img src="images/image4.gif" width="" alt="alt_text" title="image_tooltip">

   </td>
  </tr>
</table>


<h3>5. Environment Support</h3>




* BNB Smart Chain Testnet: [https://testnet-marketplace.mindpress.io](https://testnet-marketplace.mindpress.io)  (VPN required in some areas)

<h3>6. Technical Design </h3>


<h4>6.1 Tech Stack</h4>




* Greenfield
* Solidity
* Typescript
* Foundry

<h4>6.2 Workflow</h4>


The Greenfield Blockchain offers a comprehensive set of resources, including buckets, objects, and groups, which can be mirrored on the BNB Smart Chain (BSC) as non-fungible tokens (NFTs) adhering to the ERC-721 standard. Buckets serve as logical containers for storing objects, where an object represents a fundamental storage unit containing data and metadata. Groups are collections of accounts with similar permissions. These resources, along with group members’ permissions as ERC-1155 tokens, can be mirrored on the BSC. Currently, these NFTs are non-transferable but will gain transferability soon. Smart contracts on BSC can directly manage these mirrored resources, impacting storage formats, access permissions, and other data aspects on Greenfield. This integration enhances flexibility and accessibility, streamlining and optimizing data management across both platforms.

To learn more about the mirroring implementation details, please read [this doc](https://docs.bnbchain.org/bnb-greenfield/core-concept/cross-chain/mirror/)

To solve her problem with resource mirroring, Alice should complete the following:



1. Create a group on Greenfield by MindPress Marketplace contract.
2. Bind the group with the object on Greenfield by MindPress Marketplace contract.
3. List the group on the BSC data marketplace smart contract, setting the price while the binding is complete.

![image10](https://github.com/bnb-chain/mindpress-data-marketplace/assets/165376388/2dd0d43d-21a4-4906-b8ea-7c891713e604)




To access data assets from BSC


![image8](https://github.com/bnb-chain/mindpress-data-marketplace/assets/165376388/24a02829-dd22-4d1f-bb0d-f25814142db1)



Bob should spend a certain amount of BNB, buying permission to become a member of the group so that he can download the object.


![image10](https://github.com/bnb-chain/mindpress-data-marketplace/assets/165376388/825e9195-5189-4618-a417-821d87b7f8f2)



<h4>6.3 Architecture Diagram</h4>


The real power of the Greenfield ecosystem lies in its platform designed not only to store the data, but also to support the creation of value based on the data assets and its related economy.

The first layer is the Cross-Chain Communication Layer, which is responsible for handling and verifying the communication packages between the BSC and the Greenfield blockchain networks. 

The second layer is the Resource Mirror Layer. This layer manages the resource assets defined on Greenfield, which are then mirrored onto BSC. 

At the top of the Greenfield ecosystem is the Application Layer. This layer consists of smart contracts that are developed by the community on BSC, enabling them to operate the mirrored resource entities on the Resource Mirror Layer. 



* Greenfield Cross-Chain Framework



![image4](https://github.com/bnb-chain/mindpress-data-marketplace/assets/165376388/a940de42-07c3-46fc-9183-7910a347b4c2)


MindPress Data Marketplace is built on Greenfield ecosystem, including three transaction types below.



* Create Space
![image7](https://github.com/bnb-chain/mindpress-data-marketplace/assets/165376388/7da41b74-5fd6-481d-856e-1f3960986929)








* List Object


![image9](https://github.com/bnb-chain/mindpress-data-marketplace/assets/165376388/f2fcc708-070c-4df7-88bb-dd508476a816)




* Buy Object

![image5](https://github.com/bnb-chain/mindpress-data-marketplace/assets/165376388/46851341-10ed-42e3-bf9f-eff0deb2026e)




<h4>6.4 Technical Considerations</h4>




* **CrossChain Design:** Application data is recorded on the BSC chain, objects/buckets, and their access rights are recorded on the Greenfield chain. The relayers automatically relay cross-chain packages and cross-chain ack packages between BSC and Greenfield, and MindPress contracts are able to update the application state via Greenfield contract callbacks.
* **Stateless Design:** The MindPress Data Marketplace is engineered to be stateless. The data query and object permission control involved in the application can only be interacted through the BSC chain.

<h4>6.5 Upcoming Changes</h4>




* Delist objects
* List process optimization from 2 steps to 1 step

<h3>7. Getting Started </h3>


MindPress consists of three engineering projects:



* Frontend: [https://github.com/bnb-chain/mindpress-data-marketplace](https://github.com/bnb-chain/mindpress-data-marketplace) 
* Backend: [https://github.com/bnb-chain/mindpress-data-marketplace-backend](https://github.com/bnb-chain/mindpress-data-marketplace-backend)
* Smart Contracts: [https://github.com/bnb-chain/mindpress-data-marketplace-smart-contract](https://github.com/bnb-chain/mindpress-data-marketplace-smart-contract)

<h3>8. Contributing</h3>


Thank you for considering using and contributing to MindPress! We welcome developers to utilize our open-source codebase and encourage collaboration to improve and extend its functionality. If you have any questions, feel free to reach out to us for assistance. Happy coding!

<h3>9. License</h3>


The library is licensed under the [GNU Lesser General Public License v3.0](https://www.gnu.org/licenses/lgpl-3.0.en.html), also included in our repository in the [LICENSE](https://github.com/bnb-chain/mindpress-data-marketplace/blob/main/LICENSE) file.

<h3>10. Disclaimer</h3>


The software and related documentation are under active development, all subject to potential future change without notification and not ready for production use. The code and security audit have not been fully completed and are not ready for any bug bounty. We advise you to be careful and experiment on the network at your own risk. Stay safe out there.
