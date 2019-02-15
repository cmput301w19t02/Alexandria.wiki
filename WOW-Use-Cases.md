|                      |                                                                                                                                                                |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ﻿USE CASE NAME        | **SENDMESSAGE**                                                                                                                                                    |
| Participating Actors | User, Lender                                                                                                                                                   |
| Goal                 | Send Message to Lender                                                                                                                                         |
| Trigger              | User clicks on the messaging tab and clicks on a chat                                                                                                          |
| Precondition         | User sent a request to lenderLender responded to request User revieceved message notification                                                                  |
| Postcondition        | User sends a message, lender recieves a notification                                                                                                           |
| Basic Flow           | User opens app                                                                                                                                                 |
|                      | User navigates to messaging tab                                                                                                                                |
|                      | User clicks on a desired chat                                                                                                                                  |
|                      | User reads the message                                                                                                                                         |
|                      | User clicks on the most recent chat                                                                                                                            |
|                      | Alexandria opens to a new chat window                                                                                                                          |
|                      | User reads message from lender                                                                                                                                 |
|                      | User clicks on the text field                                                                                                                                  |
|                      | keyboard appears below text field                                                                                                                              |
|                      | User types message and presses send                                                                                                                            |
|                      | Lender recieves notifcation and message                                                                                                                        |
|                      |                                                                                                                                                                |
| USE CASE NAME        | **BLOCKUSER  **                                                                                                                                                   |
| Participating Actors | User, Lender                                                                                                                                                   |
| Goal                 | User blocks the lender                                                                                                                                         |
| Trigger              | User wants to block a lender                                                                                                                                   |
| Precondition         | User doesn't want to contanct the lender any more                                                                                                              |
| Postcondition        | User blocks the lender                                                                                                                                         |
| Basic Flow           | User clicks on messaging tab                                                                                                                                   |
|                      | User clicks on a chat                                                                                                                                          |
|                      | User clicks on ellipses                                                                                                                                        |
|                      | Alexandria shows more options with ability to block user                                                                                                       |
|                      | User clicks block user                                                                                                                                         |
|                      | Popup warning appears                                                                                                                                          |
|                      | Users clicks block                                                                                                                                             |
|                      | chat is disabled                                                                                                                                               |
|                      |                                                                                                                                                                |
| USE CASE NAME        | **SendImage **                                                                                                                                                    |
| Participating Actors | User, Lender                                                                                                                                                   |
| Goal                 | Send photo to Lender                                                                                                                                           |
| Trigger              | User clicks on the messaging tab and clicks on a chat                                                                                                          |
| Precondition         | User sent a request to lenderLender responded to request User revieceved message notification                                                                  |
| Postcondition        | User sends a photo, lender recieves a notification                                                                                                             |
| Basic Flow           | User opens app                                                                                                                                                 |
|                      | User navigates to messaging tab                                                                                                                                |
|                      | User clicks on a desired chat                                                                                                                                  |
|                      | User reads the message                                                                                                                                         |
|                      | User clicks on the most recent chat                                                                                                                            |
|                      | Alexandria opens to a new chat window                                                                                                                          |
|                      |                                                                                                                                                                |
|                      | User clicks on the camera button                                                                                                                               |
|                      | Camera appears allowing user to take a photo                                                                                                                   |
|                      | User types message and presses send                                                                                                                            |
|                      | Lender recieves notifcation and message with photo                                                                                                             |
|                      |                                                                                                                                                                |
| USE CASE NAME        | **SEARCHCHAT**                                                                                                                                                  |
| Participating Actors | User                                                                                                                                                           |
| Goal                 | User finds desired chat                                                                                                                                        |
| Trigger              | User clicks on the messaging tab and clicks on search tab                                                                                                      |
| Precondition         | User sent a request to lenderLender responded to request User revieceved messagesUser types correct usertname, with whom they had a previous conversation with |
| Postcondition        | User finds desired chat                                                                                                                                        |
| Basic Flow           | User opens app                                                                                                                                                 |
|                      | User navigates to messaging tab                                                                                                                                |
|                      | User clicks on the search field                                                                                                                                |
|                      | User types a username                                                                                                                                          |
|                      | Alexandria filters chats based on old chats                                                                                                                    |