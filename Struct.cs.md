```c#
using System;
using ObjCRuntime;

namespace JumioNetverifyBinding
{
	//JumioCode Start
	public enum JumioDataCenter : uint
	{
		Us,
		Eu,
		Sg
	}

	public enum JumioCameraPosition : uint
	{
		Back,
		Front
	}

	[Native]
	public enum JumioFaceRetryReason : ulong
	{
		DeviceInLandscape,
		IProovGeneric,
		IProovGPA
	}


	//Netverify Start

	[Native]
	public enum NetverifyMRZFormat : ulong
	{
		Unknown = 0,
		Mrp,
		Mrva,
		Mrvb,
		Td1,
		Td2,
		Cnis
	}

	[Flags]
	[Native]
	public enum NetverifyDocumentType : ulong
	{
		All = 0x0,
		Passport = 1uL << 0,
		DriverLicense = 1uL << 1,
		IdentityCard = 1uL << 2,
		Visa = 1uL << 3
	}

	[Native]
	public enum NetverifyGender : ulong
	{
		Unknown,
		M,
		F,
		X
	}

	[Native]
	public enum NetverifyDocumentVariant : ulong
	{
		Unknown = 0,
		Paper,
		Plastic
	}

	[Native]
	public enum NetverifyExtractionMethod : ulong
	{
		Mrz,
		Ocr,
		Barcode,
		BarcodeOCR,
		None
	}

	[Native]
	public enum NetverifyWatchlistScreening : ulong
	{
		Default = 0,
		Enabled,
		Disabled
	}

	[Native]
	public enum NetverifyConfirmationType : ulong
	{
		Generic,
		CheckDocumentSide,
		Analyzing,
		AnalyzingResponsePass,
		AnalyzingResponseReject
	}

	[Native]
	public enum NetverifyScanMode : ulong
	{
		Undefined = 0,
		Mrz,
		Nfc,
		Barcode,
		Ocr,
		OCR_Template,
		FaceIProov,
		FaceCapture,
		Manual
	}

	[Native]
	public enum NetverifyScanSide : ulong
	{
		Front = 0,
		Back,
		Face
	}

}


```