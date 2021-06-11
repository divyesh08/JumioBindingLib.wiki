```c#
using System;

using ObjCRuntime;
using Foundation;
using UIKit;

using CoreGraphics;

//using JumioCore;
//using Netverify;

namespace JumioNetverifyBinding
{

	// JumioCore start

	//[Static]
	[Protocol]
	partial interface Constants
	{
		// extern double JumioCoreVersionNumber;
		[Field("JumioCoreVersionNumber", "__Internal")]
		double JumioCoreVersionNumber { get; }

		// extern const unsigned char [] JumioCoreVersionString;
		[Field("JumioCoreVersionString", "__Internal")]
		NSString JumioCoreVersionString { get; }

		// extern NSString *const kJMSDKBundleShortVersionKey;
		[Field("kJMSDKBundleShortVersionKey", "__Internal")]
		NSString kJMSDKBundleShortVersionKey { get; }

		// extern NSString *const kJMSDKBundleVersionKey;
		[Field("kJMSDKBundleVersionKey", "__Internal")]
		NSString kJMSDKBundleVersionKey { get; }
	}

	// @protocol JumioAppearance <NSObject>
	/*
	  Check whether adding [Model] to this declaration is appropriate.
	  [Model] is used to generate a C# class that implements this protocol,
	  and might be useful for protocols that consumers are supposed to implement,
	  since consumers can subclass the generated class instead of implementing
	  the generated interface. If consumers are not supposed to implement this
	  protocol, then [Model] is redundant and will generate code that will never
	  be used.
	*/
	[BaseType(typeof(NSObject))]
	[Protocol]
	interface JumioAppearance
	{
		//// @required +(instancetype _Nonnull)jumioAppearance;
		//[Static, Abstract]
		//[Export("jumioAppearance")]
		//JumioAppearance JumioAppearance();
	}

	// @interface JumioBaseView : UIView <JumioAppearance>
	[BaseType(typeof(UIView))]
	[Protocol]
	interface JumioBaseView : JumioAppearance
	{
		// @property (nonatomic, strong) UI_APPEARANCE_SELECTOR NSNumber * disableBlur __attribute__((annotate("ui_appearance_selector")));
		[Export("disableBlur", ArgumentSemantic.Strong)]
		NSNumber DisableBlur { get; set; }

		// @property (nonatomic, strong) UI_APPEARANCE_SELECTOR NSNumber * enableDarkMode __attribute__((annotate("ui_appearance_selector")));
		[Export("enableDarkMode", ArgumentSemantic.Strong)]
		NSNumber EnableDarkMode { get; set; }

		// @property (nonatomic, strong) UI_APPEARANCE_SELECTOR UIColor * foregroundColor __attribute__((annotate("ui_appearance_selector")));
		[Export("foregroundColor", ArgumentSemantic.Strong)]
		UIColor ForegroundColor { get; set; }

		// @property (nonatomic, strong) UI_APPEARANCE_SELECTOR NSString * customLightFontName __attribute__((annotate("ui_appearance_selector")));
		[Export("customLightFontName", ArgumentSemantic.Strong)]
		string CustomLightFontName { get; set; }

		// @property (nonatomic, strong) UI_APPEARANCE_SELECTOR NSString * customRegularFontName __attribute__((annotate("ui_appearance_selector")));
		[Export("customRegularFontName", ArgumentSemantic.Strong)]
		string CustomRegularFontName { get; set; }

		// @property (nonatomic, strong) UI_APPEARANCE_SELECTOR NSString * customMediumFontName __attribute__((annotate("ui_appearance_selector")));
		[Export("customMediumFontName", ArgumentSemantic.Strong)]
		string CustomMediumFontName { get; set; }

		// @property (nonatomic, strong) UI_APPEARANCE_SELECTOR NSString * customBoldFontName __attribute__((annotate("ui_appearance_selector")));
		[Export("customBoldFontName", ArgumentSemantic.Strong)]
		string CustomBoldFontName { get; set; }

		// @property (nonatomic, strong) UI_APPEARANCE_SELECTOR NSString * customItalicFontName __attribute__((annotate("ui_appearance_selector")));
		[Export("customItalicFontName", ArgumentSemantic.Strong)]
		string CustomItalicFontName { get; set; }
	}

	// @interface JumioPositiveButton : UIButton <JumioAppearance>
	[BaseType(typeof(UIButton))]
	[Protocol]
	interface JumioPositiveButton : JumioAppearance
	{
		// @property (nonatomic, strong) UIColor * borderColor __attribute__((annotate("ui_appearance_selector")));
		[Export("borderColor", ArgumentSemantic.Strong)]
		UIColor BorderColor { get; set; }

		// -(void)setBackgroundColor:(UIColor *)backgroundColor forState:(UIControlState)state __attribute__((annotate("ui_appearance_selector")));
		[Export("setBackgroundColor:forState:")]
		void SetBackgroundColor(UIColor backgroundColor, UIControlState state);

		// -(UIColor *)backgroundColorForState:(UIControlState)state __attribute__((annotate("ui_appearance_selector")));
		[Export("backgroundColorForState:")]
		UIColor BackgroundColorForState(UIControlState state);
	}

	// @interface JumioNegativeButton : UIButton <JumioAppearance>
	[BaseType(typeof(UIButton))]
	[Protocol]
	interface JumioNegativeButton : JumioAppearance
	{
		// @property (nonatomic, strong) UIColor * borderColor __attribute__((annotate("ui_appearance_selector")));
		[Export("borderColor", ArgumentSemantic.Strong)]
		UIColor BorderColor { get; set; }

		// -(void)setBackgroundColor:(UIColor *)backgroundColor forState:(UIControlState)state __attribute__((annotate("ui_appearance_selector")));
		[Export("setBackgroundColor:forState:")]
		void SetBackgroundColor(UIColor backgroundColor, UIControlState state);

		// -(UIColor *)backgroundColorForState:(UIControlState)state __attribute__((annotate("ui_appearance_selector")));
		[Export("backgroundColorForState:")]
		UIColor BackgroundColorForState(UIControlState state);
	}

	// @interface JumioScanOverlayView : UIView <JumioAppearance>
	[BaseType(typeof(UIView))]
	[Protocol]
	interface JumioScanOverlayView : JumioAppearance
	{
		// @property (nonatomic, strong) UIColor * colorOverlayStandard __attribute__((annotate("ui_appearance_selector")));
		[Export("colorOverlayStandard", ArgumentSemantic.Strong)]
		UIColor ColorOverlayStandard { get; set; }

		// @property (nonatomic, strong) UIColor * colorOverlayValid __attribute__((annotate("ui_appearance_selector")));
		[Export("colorOverlayValid", ArgumentSemantic.Strong)]
		UIColor ColorOverlayValid { get; set; }

		// @property (nonatomic, strong) UIColor * colorOverlayInvalid __attribute__((annotate("ui_appearance_selector")));
		[Export("colorOverlayInvalid", ArgumentSemantic.Strong)]
		UIColor ColorOverlayInvalid { get; set; }

		// @property (nonatomic, strong) UIColor * colorOverlayFill __attribute__((annotate("ui_appearance_selector")));
		[Export("colorOverlayFill", ArgumentSemantic.Strong)]
		UIColor ColorOverlayFill { get; set; }

		// @property (nonatomic, strong) UIColor * scanBackgroundColor __attribute__((annotate("ui_appearance_selector")));
		[Export("scanBackgroundColor", ArgumentSemantic.Strong)]
		UIColor ScanBackgroundColor { get; set; }
	}

	// @interface JumioDeviceInfo : NSObject
	[BaseType(typeof(NSObject))]
	[Protocol]
	interface JumioDeviceInfo
	{
		// +(BOOL)isJailbrokenDevice;
		[Static]
		[Export("isJailbrokenDevice")]
		bool IsJailbrokenDevice { get; }
	}

	//[BaseType(typeof(NSObject))]
	//partial interface Constants
	//{
	//	// extern NSString *const kJMSDKBundleShortVersionKey;
	//	[Field("kJMSDKBundleShortVersionKey", "__Internal")]
	//	NSString kJMSDKBundleShortVersionKey { get; }

	//	// extern NSString *const kJMSDKBundleVersionKey;
	//	[Field("kJMSDKBundleVersionKey", "__Internal")]
	//	NSString kJMSDKBundleVersionKey { get; }
	//}

	// @interface JMSDK : NSObject
	[BaseType(typeof(NSObject))]
	[Protocol]
	interface JMSDK
	{
		// @property (nonatomic, strong) NSBundle * bundle;
		[Export("bundle", ArgumentSemantic.Strong)]
		NSBundle Bundle { get; set; }

		// @property (readonly, nonatomic, strong) NSDictionary * plistDictionary;
		[Export("plistDictionary", ArgumentSemantic.Strong)]
		NSDictionary PlistDictionary { get; }

		// -(NSString *)shortVersionString;
		[Export("shortVersionString")]
		string ShortVersionString { get; }

		// -(NSString *)versionString;
		[Export("versionString")]
		string VersionString { get; }

		// -(NSString *)sdkVersionString;
		[Export("sdkVersionString")]
		string SdkVersionString { get; }

		// -(NSString *)sdkVersionStringFull;
		[Export("sdkVersionStringFull")]
		string SdkVersionStringFull { get; }

		// -(NSString *)bundleValueForKey:(NSString *const)key;
		[Export("bundleValueForKey:")]
		string BundleValueForKey(string key);

		// +(NSString *)clientAppVersionStringFull;
		[Static]
		[Export("clientAppVersionStringFull")]
		string ClientAppVersionStringFull { get; }

		// +(BOOL)isJumioCoreAvailable;
		[Static]
		[Export("isJumioCoreAvailable")]
		bool IsJumioCoreAvailable { get; }

		// +(BOOL)isBAMCheckoutAvailable;
		[Static]
		[Export("isBAMCheckoutAvailable")]
		bool IsBAMCheckoutAvailable { get; }

		// +(BOOL)isNetverifyAvailable;
		[Static]
		[Export("isNetverifyAvailable")]
		bool IsNetverifyAvailable { get; }

		// +(BOOL)isIProovAvailable;
		[Static]
		[Export("isIProovAvailable")]
		bool IsIProovAvailable { get; }

		// +(BOOL)isMicroBlinkAvailable;
		[Static]
		[Export("isMicroBlinkAvailable")]
		bool IsMicroBlinkAvailable { get; }

		// +(BOOL)isNetverifyBarcodeFrameworkAvailable;
		[Static]
		[Export("isNetverifyBarcodeFrameworkAvailable")]
		bool IsNetverifyBarcodeFrameworkAvailable { get; }

		// +(BOOL)isJumioIProovFrameworkAvailable;
		[Static]
		[Export("isJumioIProovFrameworkAvailable")]
		bool IsJumioIProovFrameworkAvailable { get; }

		// +(BOOL)isJumioNFCAvailable;
		[Static]
		[Export("isJumioNFCAvailable")]
		bool IsJumioNFCAvailable { get; }
	}

	// @interface JMNavigationController : UINavigationController
	[BaseType(typeof(UINavigationController))]
	[Protocol]
	interface JMNavigationController
	{
	}

	//// @interface JumioAppearance (UINavigationBar) <JumioAppearance>
	//[Category]
	//[BaseType(typeof(UINavigationBar))]
	//interface UINavigationBar_JumioAppearance : JumioAppearance
	//{
	//}

	// @interface JumioNavigationBarTitleImageView : UIImageView <JumioAppearance>
	[BaseType(typeof(UIImageView))]
	[Protocol]
	interface JumioNavigationBarTitleImageView : JumioAppearance
	{
		// @property (nonatomic, strong) UIImage * titleImage __attribute__((annotate("ui_appearance_selector")));
		[Export("titleImage", ArgumentSemantic.Strong)]
		UIImage TitleImage { get; set; }
	}



	//Netverify start

	// @interface NetverifyMrzData : NSObject
	[BaseType(typeof(NSObject))]
	[Protocol]
	interface NetverifyMrzData
	{
		// @property (nonatomic, strong) NSString * line1;
		[Export("line1", ArgumentSemantic.Strong)]
		string Line1 { get; set; }

		// @property (nonatomic, strong) NSString * line2;
		[Export("line2", ArgumentSemantic.Strong)]
		string Line2 { get; set; }

		// @property (nonatomic, strong) NSString * line3;
		[Export("line3", ArgumentSemantic.Strong)]
		string Line3 { get; set; }

		// @property (assign, nonatomic) NetverifyMRZFormat format;
		[Export("format", ArgumentSemantic.Assign)]
		NetverifyMRZFormat Format { get; set; }

		// -(BOOL)idNumberValid;
		[Export("idNumberValid")]
		bool IdNumberValid { get; }

		// -(BOOL)dobValid;
		[Export("dobValid")]
		bool DobValid { get; }

		// -(BOOL)expiryDateValid;
		[Export("expiryDateValid")]
		bool ExpiryDateValid { get; }

		// -(BOOL)personalNumberValid;
		[Export("personalNumberValid")]
		bool PersonalNumberValid { get; }

		// -(BOOL)compositeValid;
		[Export("compositeValid")]
		bool CompositeValid { get; }
	}

	// @interface NetverifyDocumentData : NSObject
	[BaseType(typeof(NSObject))]
	[Protocol]
	interface NetverifyDocumentData
	{
		// @property (nonatomic, strong) NSString * _Nullable selectedCountry;
		[NullAllowed, Export("selectedCountry", ArgumentSemantic.Strong)]
		string SelectedCountry { get; set; }

		// @property (assign, nonatomic) NetverifyDocumentType selectedDocumentType;
		[Export("selectedDocumentType", ArgumentSemantic.Assign)]
		NetverifyDocumentType SelectedDocumentType { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable idNumber;
		[NullAllowed, Export("idNumber", ArgumentSemantic.Strong)]
		string IdNumber { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable personalNumber;
		[NullAllowed, Export("personalNumber", ArgumentSemantic.Strong)]
		string PersonalNumber { get; set; }

		// @property (nonatomic, strong) NSDate * _Nullable issuingDate;
		[NullAllowed, Export("issuingDate", ArgumentSemantic.Strong)]
		NSDate IssuingDate { get; set; }

		// @property (nonatomic, strong) NSDate * _Nullable expiryDate;
		[NullAllowed, Export("expiryDate", ArgumentSemantic.Strong)]
		NSDate ExpiryDate { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable issuingCountry;
		[NullAllowed, Export("issuingCountry", ArgumentSemantic.Strong)]
		string IssuingCountry { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable optionalData1;
		[NullAllowed, Export("optionalData1", ArgumentSemantic.Strong)]
		string OptionalData1 { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable optionalData2;
		[NullAllowed, Export("optionalData2", ArgumentSemantic.Strong)]
		string OptionalData2 { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable lastName;
		[NullAllowed, Export("lastName", ArgumentSemantic.Strong)]
		string LastName { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable firstName;
		[NullAllowed, Export("firstName", ArgumentSemantic.Strong)]
		string FirstName { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable rawBarcodeFirstName;
		[NullAllowed, Export("rawBarcodeFirstName", ArgumentSemantic.Strong)]
		string RawBarcodeFirstName { get; set; }

		// @property (nonatomic, strong) NSDate * _Nullable dob;
		[NullAllowed, Export("dob", ArgumentSemantic.Strong)]
		NSDate Dob { get; set; }

		// @property (assign, nonatomic) NetverifyGender gender;
		[Export("gender", ArgumentSemantic.Assign)]
		NetverifyGender Gender { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable originatingCountry;
		[NullAllowed, Export("originatingCountry", ArgumentSemantic.Strong)]
		string OriginatingCountry { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable addressLine;
		[NullAllowed, Export("addressLine", ArgumentSemantic.Strong)]
		string AddressLine { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable city;
		[NullAllowed, Export("city", ArgumentSemantic.Strong)]
		string City { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable subdivision;
		[NullAllowed, Export("subdivision", ArgumentSemantic.Strong)]
		string Subdivision { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable postCode;
		[NullAllowed, Export("postCode", ArgumentSemantic.Strong)]
		string PostCode { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable placeOfBirth;
		[NullAllowed, Export("placeOfBirth", ArgumentSemantic.Strong)]
		string PlaceOfBirth { get; set; }

		// @property (assign, nonatomic) NetverifyExtractionMethod extractionMethod;
		[Export("extractionMethod", ArgumentSemantic.Assign)]
		NetverifyExtractionMethod ExtractionMethod { get; set; }

		// @property (nonatomic, strong) NetverifyMrzData * _Nullable mrzData;
		[NullAllowed, Export("mrzData", ArgumentSemantic.Strong)]
		NetverifyMrzData MrzData { get; set; }

		// @property (nonatomic, strong) UIImage * _Nullable frontImage;
		[NullAllowed, Export("frontImage", ArgumentSemantic.Strong)]
		UIImage FrontImage { get; set; }

		// @property (nonatomic, strong) UIImage * _Nullable backImage;
		[NullAllowed, Export("backImage", ArgumentSemantic.Strong)]
		UIImage BackImage { get; set; }

		// @property (nonatomic, strong) UIImage * _Nullable faceImage;
		[NullAllowed, Export("faceImage", ArgumentSemantic.Strong)]
		UIImage FaceImage { get; set; }
	}

	// @protocol NetverifyViewControllerDelegate <NSObject>
	[Protocol, Model(AutoGeneratedName = true)]
	[BaseType(typeof(NSObject))]
	interface NetverifyViewControllerDelegate
	{
		// @optional -(void)netverifyViewController:(NetverifyViewController * _Nonnull)netverifyViewController didFinishInitializingWithError:(NetverifyError * _Nullable)error;
		[Export("netverifyViewController:didFinishInitializingWithError:")]
		void DidFinishInitializingWithError(NetverifyViewController netverifyViewController, [NullAllowed] NetverifyError error);

		// @required -(void)netverifyViewController:(NetverifyViewController * _Nonnull)netverifyViewController didFinishWithDocumentData:(NetverifyDocumentData * _Nonnull)documentData scanReference:(NSString * _Nonnull)scanReference accountId:(NSString * _Nullable)accountId authenticationResult:(BOOL)authenticationResult;
		[Abstract]
		[Export("netverifyViewController:didFinishWithDocumentData:scanReference:accountId:authenticationResult:")]
		void DidFinishWithDocumentData(NetverifyViewController netverifyViewController, NetverifyDocumentData documentData, string scanReference, [NullAllowed] string accountId, bool authenticationResult);

		// @required -(void)netverifyViewController:(NetverifyViewController * _Nonnull)netverifyViewController didCancelWithError:(NetverifyError * _Nullable)error scanReference:(NSString * _Nullable)scanReference accountId:(NSString * _Nullable)accountId;
		[Abstract]
		[Export("netverifyViewController:didCancelWithError:scanReference:accountId:")]
		void DidCancelWithError(NetverifyViewController netverifyViewController, [NullAllowed] NetverifyError error, [NullAllowed] string scanReference, [NullAllowed] string accountId);
	}

	// @protocol NetverifyUIControllerDelegate <NSObject>
	[Protocol, Model(AutoGeneratedName = true)]
	[BaseType(typeof(NSObject))]
	interface NetverifyUIControllerDelegate
	{
		// @required -(void)netverifyUIController:(NetverifyUIController * _Nonnull)netverifyUIController didFinishInitializingWithError:(NetverifyError * _Nullable)error;
		[Abstract]
		[Export("netverifyUIController:didFinishInitializingWithError:")]
		void NetverifyUIController(NetverifyUIController netverifyUIController, [NullAllowed] NetverifyError error);

		// @required -(void)netverifyUIController:(NetverifyUIController * _Nonnull)netverifyUIController shouldRequireUserConsentWithURL:(NSURL * _Nonnull)url;
		[Abstract]
		[Export("netverifyUIController:shouldRequireUserConsentWithURL:")]
		void NetverifyUIController(NetverifyUIController netverifyUIController, NSUrl url);

		// @required -(void)netverifyUIController:(NetverifyUIController * _Nonnull)netverifyUIController didDetermineAvailableCountries:(NSArray * _Nonnull)countries suggestedCountry:(NetverifyCountry * _Nullable)country;
		[Abstract]
		[Export("netverifyUIController:didDetermineAvailableCountries:suggestedCountry:")]
		void NetverifyUIController(NetverifyUIController netverifyUIController, NSObject[] countries, [NullAllowed] NetverifyCountry country);

		// @required -(void)netverifyUIController:(NetverifyUIController * _Nonnull)netverifyUIController didDetermineNextScanViewController:(NetverifyCustomScanViewController * _Nonnull)scanViewController isFallback:(BOOL)isFallback;
		[Abstract]
		[Export("netverifyUIController:didDetermineNextScanViewController:isFallback:")]
		void NetverifyUIController(NetverifyUIController netverifyUIController, NetverifyCustomScanViewController scanViewController, bool isFallback);

		// @required -(void)netverifyUIControllerDidCaptureAllParts:(NetverifyUIController * _Nonnull)netverifyUIController;
		[Abstract]
		[Export("netverifyUIControllerDidCaptureAllParts:")]
		void NetverifyUIControllerDidCaptureAllParts(NetverifyUIController netverifyUIController);

		// @required -(void)netverifyUIController:(NetverifyUIController * _Nonnull)netverifyUIController didDetermineError:(NetverifyError * _Nonnull)error retryPossible:(BOOL)retryPossible;
		[Abstract]
		[Export("netverifyUIController:didDetermineError:retryPossible:")]
		void NetverifyUIController(NetverifyUIController netverifyUIController, NetverifyError error, bool retryPossible);

		// @required -(void)netverifyUIController:(NetverifyUIController * _Nonnull)netverifyUIController didFinishWithDocumentData:(NetverifyDocumentData * _Nonnull)documentData scanReference:(NSString * _Nonnull)scanReference accountId:(NSString * _Nullable)accountId authenticationResult:(BOOL)authenticationResult;
		[Abstract]
		[Export("netverifyUIController:didFinishWithDocumentData:scanReference:accountId:authenticationResult:")]
		void NetverifyUIController(NetverifyUIController netverifyUIController, NetverifyDocumentData documentData, string scanReference, [NullAllowed] string accountId, bool authenticationResult);

		// @required -(void)netverifyUIController:(NetverifyUIController * _Nonnull)netverifyUIController didCancelWithError:(NetverifyError * _Nullable)error scanReference:(NSString * _Nullable)scanReference accountId:(NSString * _Nullable)accountId;
		[Abstract]
		[Export("netverifyUIController:didCancelWithError:scanReference:accountId:")]
		void NetverifyUIController(NetverifyUIController netverifyUIController, [NullAllowed] NetverifyError error, [NullAllowed] string scanReference, [NullAllowed] string accountId);
	}

	// @interface NetverifyConfiguration : NSObject <NSCopying>
	[BaseType(typeof(NSObject))]
	[Protocol]
	interface NetverifyConfiguration : INSCopying
	{
		// @property (nonatomic, strong) NSString * _Nullable apiToken;
		[NullAllowed, Export("apiToken", ArgumentSemantic.Strong)]
		string ApiToken { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable apiSecret;
		[NullAllowed, Export("apiSecret", ArgumentSemantic.Strong)]
		string ApiSecret { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable authorizationToken;
		[NullAllowed, Export("authorizationToken", ArgumentSemantic.Strong)]
		string AuthorizationToken { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable customerInternalReference;
		[NullAllowed, Export("customerInternalReference", ArgumentSemantic.Strong)]
		string CustomerInternalReference { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable reportingCriteria;
		[NullAllowed, Export("reportingCriteria", ArgumentSemantic.Strong)]
		string ReportingCriteria { get; set; }

		// @property (assign, nonatomic) JumioDataCenter dataCenter;
		[Export("dataCenter", ArgumentSemantic.Assign)]
		JumioDataCenter DataCenter { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable offlineToken;
		[NullAllowed, Export("offlineToken", ArgumentSemantic.Strong)]
		string OfflineToken { get; set; }

		[Wrap("WeakDelegate")]
		[NullAllowed]
		NetverifyViewControllerDelegate Delegate { get; set; }

		// @property (nonatomic, weak) id<NetverifyViewControllerDelegate> _Nullable delegate;
		[NullAllowed, Export("delegate", ArgumentSemantic.Weak)]
		NSObject WeakDelegate { get; set; }

		[Wrap("WeakCustomUIDelegate")]
		[NullAllowed]
		NetverifyUIControllerDelegate CustomUIDelegate { get; set; }

		// @property (nonatomic, weak) id<NetverifyUIControllerDelegate> _Nullable customUIDelegate;
		[NullAllowed, Export("customUIDelegate", ArgumentSemantic.Weak)]
		NSObject WeakCustomUIDelegate { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable preselectedCountry;
		[NullAllowed, Export("preselectedCountry", ArgumentSemantic.Strong)]
		string PreselectedCountry { get; set; }

		// @property (assign, nonatomic) NetverifyDocumentType preselectedDocumentTypes;
		[Export("preselectedDocumentTypes", ArgumentSemantic.Assign)]
		NetverifyDocumentType PreselectedDocumentTypes { get; set; }

		// @property (assign, nonatomic) NetverifyDocumentVariant preselectedDocumentVariant;
		[Export("preselectedDocumentVariant", ArgumentSemantic.Assign)]
		NetverifyDocumentVariant PreselectedDocumentVariant { get; set; }

		// @property (assign, nonatomic) BOOL enableIdentityVerification;
		[Export("enableIdentityVerification")]
		bool EnableIdentityVerification { get; set; }

		// @property (assign, nonatomic) BOOL enableVerification;
		[Export("enableVerification")]
		bool EnableVerification { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable userReference;
		[NullAllowed, Export("userReference", ArgumentSemantic.Strong)]
		string UserReference { get; set; }

		// @property (assign, nonatomic) NetverifyWatchlistScreening watchlistScreening;
		[Export("watchlistScreening", ArgumentSemantic.Assign)]
		NetverifyWatchlistScreening WatchlistScreening { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable watchlistSearchProfile;
		[NullAllowed, Export("watchlistSearchProfile", ArgumentSemantic.Strong)]
		string WatchlistSearchProfile { get; set; }

		// @property (assign, nonatomic) JumioCameraPosition cameraPosition;
		[Export("cameraPosition", ArgumentSemantic.Assign)]
		JumioCameraPosition CameraPosition { get; set; }

		// @property (nonatomic, strong) NSString * _Nullable callbackUrl;
		[NullAllowed, Export("callbackUrl", ArgumentSemantic.Strong)]
		string CallbackUrl { get; set; }

		// @property (assign, nonatomic) BOOL dataExtractionOnMobileOnly;
		[Export("dataExtractionOnMobileOnly")]
		bool DataExtractionOnMobileOnly { get; set; }

		// @property (assign, nonatomic) BOOL sendDebugInfoToJumio;
		[Export("sendDebugInfoToJumio")]
		bool SendDebugInfoToJumio { get; set; }

		// @property (assign, nonatomic) UIStatusBarStyle statusBarStyle;
		[Export("statusBarStyle", ArgumentSemantic.Assign)]
		UIStatusBarStyle StatusBarStyle { get; set; }
	}

	// @interface NetverifyViewController : JMNavigationController
	[BaseType(typeof(JMNavigationController))]
	[Protocol]
	interface NetverifyViewController
	{
		// -(instancetype _Nonnull)initWithConfiguration:(NetverifyConfiguration * _Nonnull)configuration;
		[Export("initWithConfiguration:")]
		IntPtr Constructor(NetverifyConfiguration configuration);

		// +(NSString * _Nonnull)sdkVersion;
		[Static]
		[Export("sdkVersion")]
		string SdkVersion { get; }

		// -(NSUUID * _Nullable)debugID;
		[NullAllowed, Export("debugID")]
		NSUuid DebugID { get; }

		// -(void)destroy;
		[Export("destroy")]
		void Destroy();
	}

	// @interface NetverifyError : NSObject
	[BaseType(typeof(NSObject))]
	[Protocol]
	interface NetverifyError
	{
		// @property (readonly, nonatomic, strong) NSString * code;
		[Export("code", ArgumentSemantic.Strong)]
		string Code { get; }

		// @property (readonly, nonatomic, strong) NSString * message;
		[Export("message", ArgumentSemantic.Strong)]
		string Message { get; }
	}

	// @interface NetverifyPositiveButton : JumioPositiveButton
	[BaseType(typeof(JumioPositiveButton))]
	[Protocol]
	interface NetverifyPositiveButton
	{
	}

	// @interface NetverifyNegativeButton : JumioNegativeButton
	[BaseType(typeof(JumioNegativeButton))]
	[Protocol]
	interface NetverifyNegativeButton
	{
	}

	// @interface NetverifyFallbackButton : UIButton <JumioAppearance>
	[BaseType(typeof(UIButton))]
	[Protocol]
	interface NetverifyFallbackButton : JumioAppearance
	{
		// @property (nonatomic, strong) UIColor * borderColor __attribute__((annotate("ui_appearance_selector")));
		[Export("borderColor", ArgumentSemantic.Strong)]
		UIColor BorderColor { get; set; }

		// -(void)setBackgroundColor:(UIColor *)backgroundColor forState:(UIControlState)state __attribute__((annotate("ui_appearance_selector")));
		[Export("setBackgroundColor:forState:")]
		void SetBackgroundColor(UIColor backgroundColor, UIControlState state);

		// -(UIColor *)backgroundColorForState:(UIControlState)state __attribute__((annotate("ui_appearance_selector")));
		[Export("backgroundColorForState:")]
		UIColor BackgroundColorForState(UIControlState state);
	}

	// @interface NetverifyBaseView : JumioBaseView
	[BaseType(typeof(JumioBaseView))]
	[Protocol]
	interface NetverifyBaseView
	{
	}

	// @interface NetverifyDocumentSelectionButton : UIButton <JumioAppearance>
	[BaseType(typeof(UIButton))]
	[Protocol]
	interface NetverifyDocumentSelectionButton : JumioAppearance
	{
		// -(void)setBackgroundColor:(UIColor *)backgroundColor forState:(UIControlState)state __attribute__((annotate("ui_appearance_selector")));
		[Export("setBackgroundColor:forState:")]
		void SetBackgroundColor(UIColor backgroundColor, UIControlState state);

		// -(UIColor *)backgroundColorForState:(UIControlState)state __attribute__((annotate("ui_appearance_selector")));
		[Export("backgroundColorForState:")]
		UIColor BackgroundColorForState(UIControlState state);

		// -(void)setIconColor:(UIColor *)iconColor forState:(UIControlState)state __attribute__((annotate("ui_appearance_selector")));
		[Export("setIconColor:forState:")]
		void SetIconColor(UIColor iconColor, UIControlState state);

		// -(UIColor *)iconColorForState:(UIControlState)state __attribute__((annotate("ui_appearance_selector")));
		[Export("iconColorForState:")]
		UIColor IconColorForState(UIControlState state);
	}

	// @interface NetverifyDocumentSelectionHeaderView : UIView <JumioAppearance>
	[BaseType(typeof(UIView))]
	[Protocol]
	interface NetverifyDocumentSelectionHeaderView : JumioAppearance
	{
		// @property (nonatomic, strong) UIColor * iconColor __attribute__((annotate("ui_appearance_selector")));
		[Export("iconColor", ArgumentSemantic.Strong)]
		UIColor IconColor { get; set; }

		// @property (nonatomic, strong) UIColor * titleColor __attribute__((annotate("ui_appearance_selector")));
		[Export("titleColor", ArgumentSemantic.Strong)]
		UIColor TitleColor { get; set; }
	}

	// @interface ISOCountryConverter : NSObject
	[BaseType(typeof(NSObject))]
	[Protocol]
	interface ISOCountryConverter
	{
		// +(NSString *)convertToAlpha2:(NSString *)alpha3;
		[Static]
		[Export("convertToAlpha2:")]
		string ConvertToAlpha2(string alpha3);

		// +(NSString *)convertToAlpha3:(NSString *)alpha2;
		[Static]
		[Export("convertToAlpha3:")]
		string ConvertToAlpha3(string alpha2);
	}

	// @interface NetverifyScanOverlayView : JumioScanOverlayView <JumioAppearance>
	[BaseType(typeof(JumioScanOverlayView))]
	[Protocol]
	interface NetverifyScanOverlayView : JumioAppearance
	{
	}

	// @protocol NetverifyCustomScanViewControllerDelegate <NSObject>
	[Protocol, Model(AutoGeneratedName = true)]
	[BaseType(typeof(NSObject))]
	interface NetverifyCustomScanViewControllerDelegate
	{
		// @required -(void)netverifyCustomScanViewController:(NetverifyCustomScanViewController * _Nonnull)customScanView shouldDisplayLegalAdvice:(NSString * _Nonnull)message completion:(void (^ _Nonnull)(void))completion;
		[Abstract]
		[Export("netverifyCustomScanViewController:shouldDisplayLegalAdvice:completion:")]
		void NetverifyCustomScanViewController(NetverifyCustomScanViewController customScanView, string message, Action completion);

		// @required -(void)netverifyCustomScanViewController:(NetverifyCustomScanViewController * _Nonnull)customScanView shouldDisplayConfirmationWithImageView:(NetverifyConfirmationImageView * _Nonnull)view type:(NetverifyConfirmationType)type text:(NSString * _Nonnull)text confirmation:(void (^ _Nullable)(void))confirmation retake:(void (^ _Nullable)(void))retake;
		[Abstract]
		[Export("netverifyCustomScanViewController:shouldDisplayConfirmationWithImageView:type:text:confirmation:retake:")]
		void NetverifyCustomScanViewController(NetverifyCustomScanViewController customScanView, NetverifyConfirmationImageView view, NetverifyConfirmationType type, string text, [NullAllowed] Action confirmation, [NullAllowed] Action retake);

		//// @required -(void)netverifyCustomScanViewController:(NetverifyCustomScanViewController * _Nonnull)customScanView shouldDisplayNoUSAddressFoundHint:(NSString * _Nonnull)message confirmation:(void (^ _Nonnull)(void))confirmation;
		//[Abstract]
		//[Export("netverifyCustomScanViewController:shouldDisplayNoUSAddressFoundHint:confirmation:")]
		//void NetverifyCustomScanViewController(NetverifyCustomScanViewController customScanView, string message, Action confirmation);

		// @required -(void)netverifyCustomScanViewControllerStartedBiometricAnalysis:(NetverifyCustomScanViewController * _Nonnull)customScanView;
		[Abstract]
		[Export("netverifyCustomScanViewControllerStartedBiometricAnalysis:")]
		void NetverifyCustomScanViewControllerStartedBiometricAnalysis(NetverifyCustomScanViewController customScanView);

		// @required -(void)netverifyCustomScanViewController:(NetverifyCustomScanViewController * _Nonnull)customScanView shouldDisplayHelpWithText:(NSString * _Nonnull)message animationView:(UIView * _Nonnull)animationView forReason:(JumioFaceRetryReason)retryReason;
		[Abstract]
		[Export("netverifyCustomScanViewController:shouldDisplayHelpWithText:animationView:forReason:")]
		void NetverifyCustomScanViewController(NetverifyCustomScanViewController customScanView, string message, UIView animationView, JumioFaceRetryReason retryReason);

		// @optional -(void)netverifyCustomScanViewController:(NetverifyCustomScanViewController * _Nonnull)customScanView shouldDisplayBlurHint:(NSString * _Nonnull)message;
		[Export("netverifyCustomScanViewController:shouldDisplayBlurHint:")]
		void NetverifyCustomScanViewController(NetverifyCustomScanViewController customScanView, string message);

		// @optional -(void)netverifyCustomScanViewControllerWillPrepareIProovController:(NetverifyCustomScanViewController * _Nonnull)customScanView;
		[Export("netverifyCustomScanViewControllerWillPrepareIProovController:")]
		void NetverifyCustomScanViewControllerWillPrepareIProovController(NetverifyCustomScanViewController customScanView);

		// @optional -(void)netverifyCustomScanViewControllerWillPresentIProovController:(NetverifyCustomScanViewController * _Nonnull)customScanView;
		[Export("netverifyCustomScanViewControllerWillPresentIProovController:")]
		void NetverifyCustomScanViewControllerWillPresentIProovController(NetverifyCustomScanViewController customScanView);
	}

	// @interface NetverifyCustomScanViewController : UIViewController
	[BaseType(typeof(UIViewController))]
	[Protocol]
	interface NetverifyCustomScanViewController
	{
		[Wrap("WeakCustomScanViewControllerDelegate")]
		NetverifyCustomScanViewControllerDelegate CustomScanViewControllerDelegate { get; set; }

		// @property (assign, nonatomic) id<NetverifyCustomScanViewControllerDelegate> _Nonnull customScanViewControllerDelegate;
		[NullAllowed, Export("customScanViewControllerDelegate", ArgumentSemantic.Assign)]
		NSObject WeakCustomScanViewControllerDelegate { get; set; }

		// @property (nonatomic, strong) UIView * _Nonnull customOverlayLayer;
		[Export("customOverlayLayer", ArgumentSemantic.Strong)]
		UIView CustomOverlayLayer { get; set; }

		// -(BOOL)isFallbackAvailable;
		[Export("isFallbackAvailable")]
		bool IsFallbackAvailable { get; }

		// -(void)switchToFallback;
		[Export("switchToFallback")]
		void SwitchToFallback();

		// -(BOOL)hasFlash;
		[Export("hasFlash")]
		bool HasFlash { get; }

		// -(BOOL)hasMultipleCameras;
		[Export("hasMultipleCameras")]
		bool HasMultipleCameras { get; }

		// -(BOOL)isFlashOn;
		[Export("isFlashOn")]
		bool IsFlashOn { get; }

		// -(JumioCameraPosition)currentCameraPosition;
		[Export("currentCameraPosition")]
		JumioCameraPosition CurrentCameraPosition { get; }

		// -(BOOL)isImagePicker;
		[Export("isImagePicker")]
		bool IsImagePicker { get; }

		// -(void)takeImage;
		[Export("takeImage")]
		void TakeImage();

		// -(BOOL)canToggleFlash;
		[Export("canToggleFlash")]
		bool CanToggleFlash { get; }

		// -(void)toggleFlash;
		[Export("toggleFlash")]
		void ToggleFlash();

		// -(BOOL)canSwitchCamera;
		[Export("canSwitchCamera")]
		bool CanSwitchCamera { get; }

		// -(void)switchCamera;
		[Export("switchCamera")]
		void SwitchCamera();

		// -(void)retryScan;
		[Export("retryScan")]
		void RetryScan();

		// -(void)pauseScan;
		[Export("pauseScan")]
		void PauseScan();

		// -(CGRect)overlayFrame;
		[Export("overlayFrame")]
		CGRect OverlayFrame { get; }

		// -(NSString * _Nonnull)localizedShortHelpText;
		[Export("localizedShortHelpText")]
		string LocalizedShortHelpText { get; }

		// -(NSString * _Nonnull)localizedLongHelpText;
		[Export("localizedLongHelpText")]
		string LocalizedLongHelpText { get; }

		// -(NSUInteger)currentStep;
		[Export("currentStep")]
		nuint CurrentStep { get; }

		// -(NSUInteger)totalSteps;
		[Export("totalSteps")]
		nuint TotalSteps { get; }

		// -(NetverifyScanMode)currentScanMode;
		[Export("currentScanMode")]
		NetverifyScanMode CurrentScanMode { get; }

		// @property (assign, nonatomic) CGFloat verticalRoiOffset;
		[Export("verticalRoiOffset")]
		nfloat VerticalRoiOffset { get; set; }

		// @property (assign, nonatomic) CGFloat brandingLogoTopMargin;
		[Export("brandingLogoTopMargin")]
		nfloat BrandingLogoTopMargin { get; set; }
	}

	// @interface NetverifyCountry : NSObject
	[BaseType(typeof(NSObject))]
	[Protocol]
	interface NetverifyCountry
	{
		// @property (readonly, nonatomic, strong) NSString * _Nonnull code;
		[Export("code", ArgumentSemantic.Strong)]
		string Code { get; }

		// @property (readonly, nonatomic, strong) NSString * _Nonnull name;
		[Export("name", ArgumentSemantic.Strong)]
		string Name { get; }

		// @property (readonly, nonatomic, strong) NSArray<NetverifyDocument *> * _Nonnull documents;
		[Export("documents", ArgumentSemantic.Strong)]
		NetverifyDocument[] Documents { get; }
	}

	// @interface NetverifyDocument : NSObject
	[BaseType(typeof(NSObject))]
	[Protocol]
	interface NetverifyDocument
	{
		// @property (readonly, nonatomic, strong) NSString * countryCode;
		[Export("countryCode", ArgumentSemantic.Strong)]
		string CountryCode { get; }

		// @property (readonly, assign, nonatomic) NetverifyDocumentType type;
		[Export("type", ArgumentSemantic.Assign)]
		NetverifyDocumentType Type { get; }

		// @property (assign, nonatomic) NetverifyDocumentVariant selectedVariant;
		[Export("selectedVariant", ArgumentSemantic.Assign)]
		NetverifyDocumentVariant SelectedVariant { get; set; }

		// -(BOOL)supportsPaperVariant;
		[Export("supportsPaperVariant")]
		bool SupportsPaperVariant { get; }

		// -(BOOL)supportsPlasticVariant;
		[Export("supportsPlasticVariant")]
		bool SupportsPlasticVariant { get; }

		// -(BOOL)hasMultipleVariants;
		[Export("hasMultipleVariants")]
		bool HasMultipleVariants { get; }
	}

	// @interface NetverifyUIController : NSObject
	[BaseType(typeof(NSObject))]
	[Protocol]
	interface NetverifyUIController
	{
		// -(instancetype _Nonnull)initWithConfiguration:(NetverifyConfiguration * _Nonnull)configuration;
		[Export("initWithConfiguration:")]
		IntPtr Constructor(NetverifyConfiguration configuration);

		// -(void)setupWithDocument:(NetverifyDocument * _Nonnull)document;
		[Export("setupWithDocument:")]
		void SetupWithDocument(NetverifyDocument document);

		// -(void)userConsentGiven:(BOOL)isAccepted;
		[Export("userConsentGiven:")]
		void UserConsentGiven(bool isAccepted);

		// -(void)cancel;
		[Export("cancel")]
		void Cancel();

		// -(void)retryAfterError;
		[Export("retryAfterError")]
		void RetryAfterError();

		// +(NSString * _Nonnull)sdkVersion;
		[Static]
		[Export("sdkVersion")]
		string SdkVersion { get; }

		// -(NSUUID * _Nullable)debugID;
		[NullAllowed, Export("debugID")]
		NSUuid DebugID { get; }

		// -(void)destroy;
		[Export("destroy")]
		void Destroy();
	}

	// @interface NetverifyConfirmationImageView : UIView
	[BaseType(typeof(UIView))]
	[Protocol]
	interface NetverifyConfirmationImageView
	{
		// @property (readonly, assign, nonatomic) CGSize imageSize;
		[Export("imageSize", ArgumentSemantic.Assign)]
		CGSize ImageSize { get; }
	}

	// @interface NVScanController : NSObject
	[BaseType(typeof(NSObject))]
	[Protocol]
	interface NVScanController
	{
	}

	// @interface NetverifyIProovScanView : UIView <JumioAppearance>
	[BaseType(typeof(UIView))]
	[Protocol]
	interface NetverifyIProovScanView : JumioAppearance
	{
		// @property (nonatomic, strong) UI_APPEARANCE_SELECTOR UIColor * iProovLivenessTintColor __attribute__((annotate("ui_appearance_selector")));
		[Export("iProovLivenessTintColor", ArgumentSemantic.Strong)]
		UIColor IProovLivenessTintColor { get; set; }

		// @property (nonatomic, strong) UI_APPEARANCE_SELECTOR UIColor * iProovLineColor __attribute__((annotate("ui_appearance_selector")));
		[Export("iProovLineColor", ArgumentSemantic.Strong)]
		UIColor IProovLineColor { get; set; }

		// @property (nonatomic, strong) UI_APPEARANCE_SELECTOR UIColor * iProovReadyTintColor __attribute__((annotate("ui_appearance_selector")));
		[Export("iProovReadyTintColor", ArgumentSemantic.Strong)]
		UIColor IProovReadyTintColor { get; set; }

		// @property (nonatomic, strong) UI_APPEARANCE_SELECTOR UIColor * iProovNotReadyTintColor __attribute__((annotate("ui_appearance_selector")));
		[Export("iProovNotReadyTintColor", ArgumentSemantic.Strong)]
		UIColor IProovNotReadyTintColor { get; set; }

		// @property (nonatomic, strong) UI_APPEARANCE_SELECTOR UIColor * iProovHeaderTextColor __attribute__((annotate("ui_appearance_selector")));
		[Export("iProovHeaderTextColor", ArgumentSemantic.Strong)]
		UIColor IProovHeaderTextColor { get; set; }

		// @property (nonatomic, strong) UI_APPEARANCE_SELECTOR UIColor * iProovHeaderBackgroundColor __attribute__((annotate("ui_appearance_selector")));
		[Export("iProovHeaderBackgroundColor", ArgumentSemantic.Strong)]
		UIColor IProovHeaderBackgroundColor { get; set; }

		// @property (nonatomic, strong) UI_APPEARANCE_SELECTOR UIColor * iProovCloseButtonTintColor __attribute__((annotate("ui_appearance_selector")));
		[Export("iProovCloseButtonTintColor", ArgumentSemantic.Strong)]
		UIColor IProovCloseButtonTintColor { get; set; }

		// @property (nonatomic, strong) UI_APPEARANCE_SELECTOR UIColor * iProovFooterTextColor __attribute__((annotate("ui_appearance_selector")));
		[Export("iProovFooterTextColor", ArgumentSemantic.Strong)]
		UIColor IProovFooterTextColor { get; set; }

		// @property (nonatomic, strong) UI_APPEARANCE_SELECTOR UIColor * iProovFooterBackgroundColor __attribute__((annotate("ui_appearance_selector")));
		[Export("iProovFooterBackgroundColor", ArgumentSemantic.Strong)]
		UIColor IProovFooterBackgroundColor { get; set; }

		// @property (nonatomic, strong) UI_APPEARANCE_SELECTOR UIColor * iProovLivenessScanningTintColor __attribute__((annotate("ui_appearance_selector")));
		[Export("iProovLivenessScanningTintColor", ArgumentSemantic.Strong)]
		UIColor IProovLivenessScanningTintColor { get; set; }

		// @property (nonatomic, strong) UI_APPEARANCE_SELECTOR UIColor * iProovProgressBarColor __attribute__((annotate("ui_appearance_selector")));
		[Export("iProovProgressBarColor", ArgumentSemantic.Strong)]
		UIColor IProovProgressBarColor { get; set; }
	}

}

```