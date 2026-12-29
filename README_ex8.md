# Smart Campus Parking - Exercise 8 Submission

## Team Details
* **Student 1:** Yair Zaidsher | 206019747
* **Student 2:** [Full Name] | [ID]
* **GitHub Repository:** [https://github.com/YairZaid/smart-campus-parking-ex8]
* **Course:** 61756 - Software Engineering Methods, Braude College of Engineering, Karmiel

## Build & Verify (No MySQL Needed for Domain Tests)
1. Open `ex8/pom.xml` in IntelliJ IDEA Ultimate (BellSoft Liberica Full JDK 25) and run **Sync All Maven Projects** (`Ctrl + Shift + O`).
2. Run `ParkingDomainPatternsTest` directly from IntelliJ (or `mvn test -pl parking-server -Dtest=ParkingDomainPatternsTest`) -> **6/6 GREEN** in-memory.
3. Verify existing suites remain GREEN (`OcsfPlusFrameworkTest`, `ParkingClientServiceTest`, `ParkingBoardControllerTest`).

## Verification Checklist
- [x] `AvailableState` & `ReservedState` (`test01`) - PASSED
- [x] `StandardZoneStrategy` & `PeakHoursPricingStrategy` (`test02`) - PASSED
- [x] `AuditLogReservationDecorator` (`test03`) - PASSED
- [x] `QuotaValidationDecorator` (`test04`) - PASSED
- [x] AI-assisted `test05_maintenanceSpotAndQuotaReleaseRecovery` - PASSED
- [x] `SpotEventPublisher` & `AuditSpotObserver` (`test06`) - PASSED
