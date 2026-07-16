# GameMaker Photon Multiplayer

An incremental test project exploring the official [GMEXT-Photon](https://github.com/YoYoGames/GMEXT-Photon) extension for GameMaker. 

The goal of this repository is to establish a solid, scalable foundation for Real-Time Multiplayer games by implementing features step-by-step, ensuring networking stability and proper architecture.

## 🗺️ Incremental Roadmap

This project is built following a strict incremental approach to isolate networking complexities:

- [ ] **Milestone 1:** Connection & Ping (Communicating with the Master Server).
- [ ] **Milestone 2:** Matchmaking & Lobbies (Joining or creating random rooms).
- [ ] **Milestone 3:** The "Hello World" of Multiplayer (Local and remote player instantiation).
- [ ] **Milestone 4:** Basic Communication (Raising Events and sending triggers).
- [ ] **Milestone 5:** Continuous Synchronization (Sending X/Y properties to sync movement).
- [ ] **Milestone 6:** Photon Chat Integration (Optional - Text messaging).

## 🛠️ Prerequisites

To run this project locally, you will need:
*   [GameMaker](https://gamemaker.io/) (Latest version recommended)
*   A free account at [Photon Engine](https://www.photonengine.com/)
*   Two distinct **App IDs** from Photon (One for Realtime, one for Chat)

**Security Note:** 
App IDs are *never* hardcoded in this repository. To run this project, you must input your own App IDs directly into the GameMaker IDE via the `GMEXT-Photon` Extension Options.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
