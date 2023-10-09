**21CY681– Internet Protocol lab**

**ASSIGNMENT -8**

**Name: V.S.Sabarish**

**Register Number : CB.SC.P2CYS23001**

**Title: Analyzing Decentralized Network Protocol**

1.)Download the BitTorrent software from the given link https://www.bittorrent.com/.

![1](https://github.com/sabu4947/IP-LAB-Experiment-8-Analyzing-Decentralized-Network-Protocol/assets/54542719/3afcef5b-93ec-455f-b5d0-37d07e76b93c)

2.) Then download any one Torrent file and then save it on your device.

![2](https://github.com/sabu4947/IP-LAB-Experiment-8-Analyzing-Decentralized-Network-Protocol/assets/54542719/dcee25c3-c1e2-499a-829f-c0c8f1c531b8)

3.) Open Wireshark in the background by choosing the appropriate interface.

![3a](https://github.com/sabu4947/IP-LAB-Experiment-8-Analyzing-Decentralized-Network-Protocol/assets/54542719/1295a578-c2b3-4105-8946-68a94ac6d3e6)

![3b](https://github.com/sabu4947/IP-LAB-Experiment-8-Analyzing-Decentralized-Network-Protocol/assets/54542719/2cc836ce-7a4a-4ce0-a0d7-e1e025343cae)

4.) Then open your torrent file and start the download at least 20%. Stop the capture and
document the answers to the following questions:

![4](https://github.com/sabu4947/IP-LAB-Experiment-8-Analyzing-Decentralized-Network-Protocol/assets/54542719/921e737e-db97-4004-8f9f-23f79c11dc48)

We can see that we have downloaded about 50% of the file.

4.a) Give a detailed study about the working of BitTorrent in your downloading scenario.

* BitTorrent peer-to-peer (P2P) protocol **finds users with files other users want and then downloads pieces of the files from those users simultaneously. **
* Once connected, a BitTorrent client downloads bits of the files in the torrent in small pieces, downloading all the data it can get.
* Once the BitTorrent client has some data, it can then begin to upload that data to other BitTorrent clients in the swarm. 
* In this way, everyone downloading a torrent is also uploading the same torrent. This speeds up everyone’s download speed.

4.b) Working of Bittorrent

BitTorrent is a peer-to-peer protocol, which means that the computers in a BitTorrent “swarm” (a group of computers downloading and uploading the same torrent) transfer data between each other without the need for a central server.

4.c) Protocol Level Analysis

* Analyzing the BitTorrent protocol at the protocol level involves understanding how the various components of the protocol work together to enable efficient file sharing over a distributed network of peers. 
* Analyzing the BitTorrent protocol involves understanding the behavior of clients, how they exchange messages, and how they optimize resource usage to efficiently share files among peers. 
* It also involves examining security and privacy considerations, as well as how various extensions and features (like magnet links and selective downloading) enhance the protocol's functionality.

4.d) Tracker's Status

![tracker status](https://github.com/sabu4947/IP-LAB-Experiment-8-Analyzing-Decentralized-Network-Protocol/assets/54542719/85ea68a7-3bfc-4e2d-82e0-830351961e3a)

The "tracker" of a P2P system is used to lookup which peers hold (or partially hold) a given object. There are various designs for the tracker function, from a single-server tracker, to multiple-server tracker system, to DHT-based serverless systems.

4.e) DHT Status

![dht status](https://github.com/sabu4947/IP-LAB-Experiment-8-Analyzing-Decentralized-Network-Protocol/assets/54542719/e88537d8-52a6-415e-a2c6-38a5c2bb40b5)

The Distributed Hash Table (DHT) network is a feature in uTorrent that allows us to download torrents from other users who have not shared their torrent file. By enabling DHT, we can improve the stability of the torrent downloads and increase the number of sources for our file.


4.f) Identify other peers involved in the communication

![peers](https://github.com/sabu4947/IP-LAB-Experiment-8-Analyzing-Decentralized-Network-Protocol/assets/54542719/690d5a9e-29ca-4a93-9404-3620a24933e6)

4.g) Try to identify the name of the file downloaded.

![name a](https://github.com/sabu4947/IP-LAB-Experiment-8-Analyzing-Decentralized-Network-Protocol/assets/54542719/89ba4c27-4109-456d-b72d-bfa85a1f3756)

In the filter, we can filter out 200-OK responses and see the data of the website.

We can also see metadata of the file being transferred in the form of hash in the UDP filter

![udp](https://github.com/sabu4947/IP-LAB-Experiment-8-Analyzing-Decentralized-Network-Protocol/assets/54542719/48537a15-4377-4d68-8f51-19152ec9c12d)

5.)Try to export the 20% of data you have captured as traffic in Wireshark while downloading
files in Torrent.

To export - We can use the filter "bittorrent" and select all packets and export the selected
packets

![bit](https://github.com/sabu4947/IP-LAB-Experiment-8-Analyzing-Decentralized-Network-Protocol/assets/54542719/54d9b77c-66bd-45e0-8486-321319d37417)

6.)After the Download completes and when it starts seeding, open the Wireshark and analyze the information being transferred in that traffic. Document the difference in Network traffic.

![seed](https://github.com/sabu4947/IP-LAB-Experiment-8-Analyzing-Decentralized-Network-Protocol/assets/54542719/d7c6a92c-aa8f-4e5c-beda-4a2739007196)


![last](https://github.com/sabu4947/IP-LAB-Experiment-8-Analyzing-Decentralized-Network-Protocol/assets/54542719/54abdb41-7eab-4831-96ce-e3593d407230)


Downloading - Downloading involves more varied requests for different pieces of the file.

Seeding - Seeders mainly upload pieces of the file to other peers, and the uploading traffic is
usually more consistent
















