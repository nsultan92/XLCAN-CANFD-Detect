using System;

using System.Threading;

using System.Collections.Generic;

using System.Runtime.InteropServices;

using vxlapi_NET;

namespace xlCANDemo

{

    class Class1

    {

        // ----------------------------------------------------------

        // Wait Handle Import

        // ----------------------------------------------------------

        [DllImport("kernel32.dll", SetLastError = true)]

        static extern int WaitForSingleObject(int handle, int timeOut);

        // ----------------------------------------------------------

        // Global Variables

        // ----------------------------------------------------------

        private static XLDriver CANDemo = new XLDriver();

        private static String appName = "xlCANdemoNET";

        private static XLClass.xl_driver_config driverConfig =

            new XLClass.xl_driver_config();

        private static int portHandle = -1;

        private static int eventHandle = -1;

        private static UInt64 accessMask = 0;

        private static UInt64 permissionMask = 0;

        private static Thread rxThread;

        private static bool requestSent = false;

        // ----------------------------------------------------------

        // Store All Channel Masks

        // ----------------------------------------------------------

        private static List<UInt64> channelMasks =

            new List<UInt64>();

        // ----------------------------------------------------------

        // ECU Mapping

        // ----------------------------------------------------------

        private static Dictionary<uint, string> ecuMap =

            new Dictionary<uint, string>()

        {

            { 0x633, "PSM-D" },

            { 0x614, "DCM-P" }

        };

        // ----------------------------------------------------------

        // MAIN

        // ----------------------------------------------------------

        [STAThread]

        static int Main(string[] args)

        {

            XLDefine.XL_Status status;

            Console.WriteLine(

                "--------- ECU and Channel Detection ---------");

            // ------------------------------------------------------

            // Open Driver

            // ------------------------------------------------------

            status = CANDemo.XL_OpenDriver();

            Console.WriteLine($"XL_OpenDriver: {status}");

            // ------------------------------------------------------

            // Get Driver Config

            // ------------------------------------------------------

            status = CANDemo.XL_GetDriverConfig(ref driverConfig);

            Console.WriteLine($"XL_GetDriverConfig: {status}");

            // ------------------------------------------------------

            // Detect ALL CAN / CAN FD Channels

            // ------------------------------------------------------

            for (int i = 0; i < driverConfig.channelCount; i++)

            {

                if ((driverConfig.channel[i].channelBusCapabilities &

                    XLDefine.XL_BusCapabilities.XL_BUS_ACTIVE_CAP_CAN) != 0)

                {

                    UInt64 mask = CANDemo.XL_GetChannelMask(

                        driverConfig.channel[i].hwType,

                        driverConfig.channel[i].hwIndex,

                        driverConfig.channel[i].hwChannel);

                    channelMasks.Add(mask);

                    bool canFdSupport =

                        (driverConfig.channel[i].channelCapabilities &

                        XLDefine.XL_ChannelCapabilities.XL_CHANNEL_FLAG_CANFD_ISO_SUPPORT)

                        ==

                        XLDefine.XL_ChannelCapabilities.XL_CHANNEL_FLAG_CANFD_ISO_SUPPORT;

                    Console.WriteLine(

                        $"Detected Channel: {driverConfig.channel[i].name} | " +

                        $"Mask: 0x{mask:X} | " +

                        $"CAN FD Support: {(canFdSupport ? "YES" : "NO")}");

                }

            }

            if (channelMasks.Count == 0)

            {

                Console.WriteLine("No CAN channels detected!");

                return -1;

            }

            // ------------------------------------------------------

            // Build Access Mask

            // ------------------------------------------------------

            foreach (var mask in channelMasks)

            {

                accessMask |= mask;

            }

            permissionMask = accessMask;

            // ------------------------------------------------------

            // Open Port in CAN FD Mode

            // ------------------------------------------------------

            status = CANDemo.XL_OpenPort(

                ref portHandle,

                appName,

                accessMask,

                ref permissionMask,

                16000,

                XLDefine.XL_InterfaceVersion.XL_INTERFACE_VERSION_V4,

                XLDefine.XL_BusTypes.XL_BUS_TYPE_CAN);

            Console.WriteLine($"XL_OpenPort: {status}");

            // ------------------------------------------------------

            // Configure CAN FD

            // ------------------------------------------------------

            XLClass.XLcanFdConf canFdConf =

                new XLClass.XLcanFdConf();

            // Arbitration Bitrate

            canFdConf.arbitrationBitRate = 500000;

            canFdConf.tseg1Abr = 6;

            canFdConf.tseg2Abr = 3;

            canFdConf.sjwAbr = 2;

            // Data Bitrate

            canFdConf.dataBitRate = 2000000;

            canFdConf.tseg1Dbr = 6;

            canFdConf.tseg2Dbr = 3;

            canFdConf.sjwDbr = 2;

            canFdConf.options = 0;

            status = CANDemo.XL_CanFdSetConfiguration(

                portHandle,

                accessMask,

                canFdConf);

            Console.WriteLine(

                $"XL_CanFdSetConfiguration: {status}");

            // ------------------------------------------------------

            // Set Notification

            // ------------------------------------------------------

            status = CANDemo.XL_SetNotification(

                portHandle,

                ref eventHandle,

                1);

            Console.WriteLine(

                $"XL_SetNotification: {status}");

            // ------------------------------------------------------

            // Activate Channel

            // ------------------------------------------------------

            status = CANDemo.XL_ActivateChannel(

                portHandle,

                accessMask,

                XLDefine.XL_BusTypes.XL_BUS_TYPE_CAN,

                XLDefine.XL_AC_Flags.XL_ACTIVATE_NONE);

            Console.WriteLine(

                $"XL_ActivateChannel: {status}");

            // ------------------------------------------------------

            // Start RX Thread

            // ------------------------------------------------------

            rxThread = new Thread(new ThreadStart(RXThread));

            rxThread.Start();

            // ------------------------------------------------------

            // Send Tester Present

            // ------------------------------------------------------

            CANTransmitAllChannels();

            Console.WriteLine(

                "Waiting for ECU responses... Press any key to exit");

            Console.ReadKey();

            rxThread.Abort();

            CANDemo.XL_ClosePort(portHandle);

            CANDemo.XL_CloseDriver();

            return 0;

        }

        // ----------------------------------------------------------

        // TRANSMIT

        // ----------------------------------------------------------

        public static void CANTransmitAllChannels()

        {

            foreach (var chMask in channelMasks)

            {

                // ==================================================

                // SEND CLASSICAL CAN USING CAN FD API

                // ==================================================

                XLClass.xl_canfd_event_collection txEvent =

                    new XLClass.xl_canfd_event_collection(1);

                txEvent.xlCANFDEvent[0].tag =

                    XLDefine.XL_CANFD_TX_EventTags.XL_CAN_EV_TAG_TX_MSG;

                txEvent.xlCANFDEvent[0].tagData.canId = 0x6FF;

                txEvent.xlCANFDEvent[0].tagData.dlc =

                    XLDefine.XL_CANFD_DLC.DLC_CAN_CANFD_8_BYTES;

                // IMPORTANT:

                // msgFlags = 0 means Classical CAN

                txEvent.xlCANFDEvent[0].tagData.msgFlags = 0;

                txEvent.xlCANFDEvent[0].tagData.data[0] = 0x02;

                txEvent.xlCANFDEvent[0].tagData.data[1] = 0x3E;

                txEvent.xlCANFDEvent[0].tagData.data[2] = 0x00;

                for (int i = 3; i < 8; i++)

                {

                    txEvent.xlCANFDEvent[0].tagData.data[i] = 0x00;

                }

                uint msgCntSent = 0;

                var txStatus = CANDemo.XL_CanTransmitEx(

                    portHandle,

                    chMask,

                    ref msgCntSent,

                    txEvent);

                if (txStatus == XLDefine.XL_Status.XL_SUCCESS)

                {

                    Console.WriteLine(

                        $"Tester Present Sent on Channel Mask 0x{chMask:X}");

                }

                else

                {

                    Console.WriteLine(

                        $"TX Failed on Channel 0x{chMask:X}: {txStatus}");

                }

            }

            requestSent = true;

        }

        // ----------------------------------------------------------

        // RX THREAD

        // ----------------------------------------------------------

        public static void RXThread()

        {

            XLClass.XLcanRxEvent receivedEvent =

                new XLClass.XLcanRxEvent();

            XLDefine.XL_Status xlStatus =

                XLDefine.XL_Status.XL_SUCCESS;

            while (true)

            {

                XLDefine.WaitResults waitResult =

                    (XLDefine.WaitResults)

                    WaitForSingleObject(eventHandle, 1000);

                if (waitResult != XLDefine.WaitResults.WAIT_TIMEOUT)

                {

                    xlStatus = XLDefine.XL_Status.XL_SUCCESS;

                    while (xlStatus !=

                        XLDefine.XL_Status.XL_ERR_QUEUE_IS_EMPTY)

                    {

                        xlStatus = CANDemo.XL_CanReceive(

                            portHandle,

                            ref receivedEvent);

                        if (xlStatus ==

                            XLDefine.XL_Status.XL_SUCCESS)

                        {

                            if (!requestSent)

                                continue;

                            // --------------------------------------------------

                            // RECEIVE OK

                            // --------------------------------------------------

                            if (receivedEvent.tag ==

                                XLDefine.XL_CANFD_RX_EventTags.XL_CAN_EV_TAG_RX_OK)

                            {

                                var msg =

                                    receivedEvent.tagData.canRxOkMsg;

                                // --------------------------------------------------

                                // DEBUG PRINT

                                // --------------------------------------------------

                                //Console.Write(
                                    
                                //    $"RX ID: 0x{msg.canId:X} Data: ");

                                for (int i = 0; i < ((int)msg.dlc); i++)

                                {

                                    //Console.Write(

                                    //    $"{msg.data[i]:X2} ");

                                }

                                //Console.WriteLine();

                                // --------------------------------------------------

                                // VALIDATE RESPONSE

                                // --------------------------------------------------

                                if (((int)msg.dlc) >= 3)

                                {

                                    byte sid = msg.data[1];

                                    // Positive Response to 3E

                                    if (sid == 0x7E)

                                    {

                                        uint canId = msg.canId;

                                        if (!ecuMap.ContainsKey(canId))

                                            continue;

                                        string ecuName =

                                            ecuMap[canId];

                                        Console.WriteLine(

                                            $"ECU- {ecuName} " +

                                            $"(ID: 0x{canId:X}) | " +

                                            $"Detected on Channel " +

                                            $"{receivedEvent.channelIndex + 1}");

                                    }

                                }

                            }

                        }

                    }

                }

            }

        }

    }

}
