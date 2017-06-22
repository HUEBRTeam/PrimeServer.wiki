     ____       _                _   _      _                      _
    |  _ \ _ __(_)_ __ ___   ___| \ | | ___| |___      _____  _ __| | __
    | |_) | '__| | '_ ` _ \ / _ \  \| |/ _ \ __\ \ /\ / / _ \| '__| |/ /
    |  __/| |  | | | | | | |  __/ |\  |  __/ |_ \ V  V / (_) | |  |   < 
    |_|   |_|  |_|_| |_| |_|\___|_| \_|\___|\__| \_/\_/ \___/|_|  |_|\_\
                                                                        
## Network Data for Pump It Up Prime

*   [Packets](https://github.com/HUEBRTeam/PrimeServer/tree/master/RE/Packets)  (Sample Unencrypted Packets)
*   [packets.h](https://github.com/HUEBRTeam/PrimeServer/blob/master/RE/packets.h)  (Prime Network Packet Structures)
*   [sprivk](https://github.com/HUEBRTeam/PrimeServer/blob/master/RE/sprivk) (Prime Network Private Key) 
*   [spublick](https://github.com/HUEBRTeam/PrimeServer/blob/master/RE/spublick) (Prime Network Public Key)
*   [tool](https://github.com/HUEBRTeam/PrimeServer/tree/master/RE/tool)      (Packet Dumper Tools)

## Prime Server Characteristics

*   Server IP: **115.68.108.183**
*   Server Name: **primedaemon.piugame.com**
*   Server Port: **60000**
*   Server Private Key: **Same as client**
*   Server Public Key: **Same as client**

## How the RAW transfer stuff works

This document is here to explain how packets are made for Pump It Up: Prime. On this folder we have **sprivk** as `Private Key` and **spublick** as `Public Key` for traffic.

The Sodium Encrypter/Decrypter uses both Public Key and Private Key together with a Nounce. The keys has a fixed length of 32 bytes, the nounce has 24 bytes and the final packet is also composed by a MAC of 16 bytes. In the start of the packet is the size of it. So for the packet size we will have `message length + 24 (nouce) + 16 (mac) + 4 (packet size) bytes`.

So here we have a sample packet:

    60 00 00 00 C6 A0 43 58 46 05 61 51 65 99 8E 55 72 A9 A4 EB 89 52 4D 30 04 0E D4 EE 63 A3 55 1C A7 BF 90 36 C5 D9 1C 89 C0 3F E2 68 B4 21 D3 BD 3D 50 C1 20 DA 68 DA 58 3E A6 7E 40 C2 94 89 B0 35 07 BC 25 5D AA 82 A2 1F 26 6B 62 B1 31 F9 86 A8 C7 80 87 F8 B1 CA DD A4 6C 36 89 48 4C 78 B4
    
It has 96 bytes. So the first 4 bytes (`uint32_t`) says 96 (0x60). Following we have the 24 byte nounce:

    C6 A0 43 58 46 05 61 51 65 99 8E 55 72 A9 A4 EB 89 52 4D 30 04 0E D4 EE
    
Then we have the encrypted message + MAC:

    63 A3 55 1C A7 BF 90 36 C5 D9 1C 89 C0 3F E2 68 B4 21 D3 BD 3D 50 C1 20 DA 68 DA 58 3E A6 7E 40 C2 94 89 B0 35 07 BC 25 5D AA 82 A2 1F 26 6B 62 B1 31 F9 86 A8 C7 80 87 F8 B1 CA DD A4 6C 36 89 48 4C 78 B4
    
The decrypted packet (as you can confirm with packet_fuck) is : 
    
    01 00 00 00 03 00 00 01 00 00 00 00 F7 00 00 00 39 66 32 38 35 37 65 38 33 66 32 66 65 63 37 64 30 62 62 34 66 38 38 66 32 32 66 31 34 37 35 37 00 00 00 00
    
You can see the dumps in folder [packets/rawsample](https://github.com/HUEBRTeam/PrimeServer/tree/master/RE/Packets/RawSample)

## Game Flow

This is a simplified view of the online game flow considering only the user logging in, playing three songs and quitting.

1. Client connects to TCP Port 60000 of the server
2. Client sends up [MachineInfo](https://github.com/HUEBRTeam/PrimeServer/tree/master/RE/Packets/Start) Packet (see MachineInfo flow)
3. Client receives a confirmation packet with a MachineID and waits for a user to put the usb drive
3. Builds up a [LoginPacket](https://github.com/HUEBRTeam/PrimeServer/blob/master/RE/Packets/Login/sodium_56_out_pkt.bin) with:
   * `AccessCode` => The hexstring of the .bin file inside the usb drive.
   * `MachineID` => The machine id that came on MachineInfo response
   * `PlayerID` => **0** (side of the player)
4. Sends to the server for login
5. If it receives a [ProfileBusyPacket](https://github.com/HUEBRTeam/PrimeServer/blob/master/RE/Packets/Login/ProfileBlocked.bin), it means the profile is banned. Shows the banned message.
6. If it receives a [ProfilePacket](https://github.com/HUEBRTeam/PrimeServer/blob/master/RE/Packets/Login/sodium_60_in_pkt.bin), it means the user is sucessfully logged in. Shows the user avatar.
7. The user hits center to go to the selection screen, the client sends a EnterProfilePacket with:
   * `ProfileID` => With the ProfileID field from ProfilePacket
   * `MachineID` => With the MachineID field from MachineInfo Packet.
8. The user selects a song and plays it.
9. The user goes to the song scoreboard, the games creates a [ScoreBoardPacket](https://github.com/HUEBRTeam/PrimeServer/tree/master/RE/Packets/MusicScore) with:
   * `Score` => Score of the song
   * `EXP` => EXP earned on that song
   * `PP` => PP Earned on that song
   * `ProfileID` => ProfileID field from ProfilePacket
   * `MachineID` => MachineID field from MachineInfo Packet
   * `Other fields` => TODO
10. Repeates for 1, 2 or 3 more songs
11. The game sends a RequestLevelUpInfoPacket with:
   * `ProfileID` => ProfileID field from ProfilePacket
12. The server sends back a LevelUpInfoPacket with
   * `Level` => The current level of the profile
13. Game checks if the level received is different than stored, if so shows a level up. (Single, if you level up more than one level [ which doesn't happen on legit plays ] it will only increment one level in the game, but more in the server side).
14. Game sends a ByePacket with
  * `ProfileID` => With ProfileID Field from ProfilePacket
15. Ends.

PrimeDragon has a working code that increments the PP (yeah the server **doesn't sanity check anything**): https://github.com/HUEBRTeam/PrimeDragon/blob/master/bot.py

## Machine Info Flow

TODO