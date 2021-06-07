## Fiori for iOS ARKit

This project is a SwiftUI implementation of the SAP Fiori for iOS ARKit, and is meant to leverage the Augmented Reality capabilities from the frameworks provided by Apple for various Enterprise use cases. There is currently support for ARCards.

### ARCards

The AR Cards use case is essentially annotations represented by a marker in the real world that correspond to data displayed in a card with an optional action. There is a one to one mapping of markers to cards. After creation of a scene in reality composer and the data that's associated with those positions, they can be loaded into the content view. Supports Image and Object anchors.