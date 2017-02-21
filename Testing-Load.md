    Deploy application in live-like environment  
    send a number of standard requests for a certain period
    measure the application's response time -> benchmark

    Send a huge number of standard request, fast and during a longer period
    measure the application's response time over time

    Send a huge number of random request, fast and during a longer period
    measure the application's response time over time

    Send a huge number of random request, fast and with increasing time and during a longer period
    note when the application stops responding or behaves out of the ordinary.
    
The numbers we get from these simple tests shall of course be used for verifying the SLA and ensure that the application does not grow slower after introducing new features.