# Start

## Uptime
    PS H:\> Get-WmiObject -Class Win32_OperatingSystem -ComputerName . | Select-object -Property LastBootUpTime
    
    LastBootUpTime
    --------------
    20170802050008.125600+120

## Load 
    PS H:\> Get-WmiObject -Class Win32_Processor -ComputerName . | Select-object -Property LoadPercentage

                                                                                                         LoadPercentage
                                                                                                         --------------
                                                                                                                      4

## Espace Mémoire / Swap
    PS H:\> Get-WmiObject -Class Win32_ComputerSystem -ComputerName . | Select-object -Property TotalPhysicalMemory
    
                                                                                                    TotalPhysicalMemory
                                                                                                    -------------------
                                                                                                            17054662656
    PS H:\> Get-WmiObject -Class Win32_OperatingSystem -ComputerName . | Select-object -Property TotalVirtualMemorySize,TotalVisibleMemorySize,FreePhysicalMemory,FreeSpaceInPagingFiles,FreeVirtualMemory
    
    TotalVirtualMemorySize : 33308028
    TotalVisibleMemorySize : 16654944
    FreePhysicalMemory     : 11680540
    FreeSpaceInPagingFiles : 16654944
    FreeVirtualMemory      : 27980172

## Espace disque 
    PS H:\> Get-WmiObject -Class Win32_LogicalDisk -ComputerName . | Select-object -Property Name,DriveType,Size,FreeSpace
    
    Name                                              DriveType                          Size                     FreeSpace
    ----                                              ---------                          ----                     ---------
    C:                                                        3                  255534821376                  170625495040
    H:                                                        4               399691089346560               145044164018688
    P:                                                        4                  125829115904                  102334033920
    S:                                                        4                  125829115904                  102334033920