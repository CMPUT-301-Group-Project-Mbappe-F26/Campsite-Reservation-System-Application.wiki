Class diagram for the Campsite Reservation System. It covers every class from our CRC cards, plus the service and view-model classes in the code.

- «role» boxes (Entrant, CampsiteOwner, Admin) are a User with flags set, not separate classes. Anyone who owns a campsite counts as a CampsiteOwner.
- Rating and Message are now built, as CampsiteRating, CampsiteReview and ReservationMessage (with ReservationConversation).
- The shaded **Campsite map (WOW factor)** area shows the map screen, its stateless content, the osmdroid map view and the distance/search rules.
- Yellow notes on the right explain the design patterns used: Service layer, pure rule functions, MVVM, Observer, Transaction, Singleton, state hoisting, dependency injection by parameter and Adapter.

[Open the editable diagram in draw.io](https://app.diagrams.net/#G147b6bVH_2B_pcX2snBjnjWIf0EGMHaq3#%7B%22pageId%22%3A%22NiVONQDfb89Rzb1eAaF7%22%7D)
[![UML class diagram](https://github.com/user-attachments/assets/ec3d476f-719c-40eb-940e-5ce1e2be9757)](https://github.com/user-attachments/assets/ec3d476f-719c-40eb-940e-5ce1e2be9757)

*Click the diagram to open it full size.*