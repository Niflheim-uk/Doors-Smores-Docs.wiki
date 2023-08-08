The following primary documents types (and their relationships) are supported by Doors Stores

```mermaid
graph LR;
    URS[User Requirement Specification]-->ATP[User Acceptance Test Protocol];
    SRS[Software Requirement Specification]-->STP[Software System Test Protocol];
    ADS[Architecture Design Specification]-->ITP[Software Integration Test Protocol];
    DDS[Detailed Design Specification]-->UTP[Unit Test Protocol];
    URS-->SRS;
    SRS-->ADS;
    ADS-->DDS;
```