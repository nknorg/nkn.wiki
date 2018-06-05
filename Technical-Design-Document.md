# NKN Technical Design Document

## Overview

The core of the NKN network are many connected nodes. Every node is only connected to and aware of a few other nodes called neighbors. The topology of the network is verifiable. The network is dynamic such that any node can join and leave the network at any time without causing system failures. Packets can be transmitted from any node to any other node in an efficient and verifiable route. Data can also be sent from and to client (which only sends and receives data but does not relay data or participate in consensus) without public or static IP address using their permanent NKN address with end-to-end encryption.

The relay workload can be verified using our Proof of Relay (PoR) algorithm. A small and fixed portion of the packets will be randomly selected as proof. The random selection can be verified and cannot be predicted or controlled. Proof will be sent to other nodes for payment and rewards.

A node in our network is both relayer and consensus participant. Consensus among massive nodes can be reached efficiently by only communicating with neighbors using our consensus algorithm based on Cellular Automata. Consensus is reached for every block to prevent fork.

## Table of Contents

Contents of the technical design document are separated into several parts:

- [[Distributed Data Transmission Network (DDTN)|Tech Design Doc: Distributed Data Transmission Network (DDTN)]]
- [[Proof of Relay (PoR)|Tech Design Doc: Proof of Relay (PoR)]]
- [[Consensus and Blockchain|Tech Design Doc: Consensus and Blockchain]]
- [[Relay Path Validation|Tech Design Doc: Relay Path Validation]]
- [[Verifiable Random Function (VRF)|Tech Design Doc: Verifiable Random Function (VRF)]]
- [[NKN Address Scheme|Tech Design Doc: NKN Address Scheme]]
