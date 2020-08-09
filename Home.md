# AISParser
### AIS Message Parser 1.0.0

Why another parser? Reviewed a lot of outstanding parsers and learned a lot; only hang-up was either with conversion or parsing or older/incomplete message implementation.  Not all of them had all message implemented, tag-block parsing, with NMEA 0183 TSA/VSI message linking to VDO/VDM was missing.  Lots of good code is out there; full reference review is at the bottom of the page.

The focus is on simple maintenance and updates of the core parser.

* Excel Spread-sheet (MessagePayloadBlockFormatter.xlsx) is provided to show how the blocks were created to create classes in under 10-20 mins.
* Adding a sub-type message for Type 6 and Type 8 is simple using blocks.
* Adding / Parsing data blocks follows same methodology as sub-type messages.
* Adding NMEA 0183 messages is done using dynamic attributes; look at NMESMessageBase.java.

## Requirements for AISParser

- [x] Support messages with Tag-block and non-tag-blocks.
- [x] Support messages with multiple fragments.
- [x] Support linking NMEA 0183 TSA/VSI sentence with VDO/VDM messages.
- [x] Support easy maintenance for updates when message specs are changed.
- [x] Provide event based notifications for Complete, Error, or Update (ie: TSA/VSI).
- [x] Support all ITU-R M.1371-5 Messages (1..27)
- [ ] Support all GNSS data reporting formats for Type 17 as per Recommendation ITU-R M.823 (partial; in work)
- [ ] Support all NMEA 0813 sentences (partial; in work)
- [x] Support command line interface for file processing.
- [x] Support network interface for multiple base station interface (in testing).
- [x] Support connection recovery, logging, and auto-rotation for base station interface (in testing).
- [x] Support live tracking for base station interface (in testing).
- [ ] Support all sub-type for Type 6 & Type 8 messages (partial; in work).
- [ ] Support encoding (planned).

## Dependencies

* ElsuFoundation
* Commons-codec 1.12

## Using the parser to parse file
`package elsu.parser;

import java.io.*;
import java.util.*;

import elsu.base.IEventListener;
import elsu.common.*;
import elsu.sentence.SentenceFactory;
import elsu.sentence.SentenceBase;
import elsu.support.*;

public class AISParser implements IEventListener {
	ArrayList<String> result = new ArrayList<String>();

	public AISParser() {
		getSentenceFactory().addEventListener(this);
	}
	
	private void parseMessageFile(ConfigLoader config, InputStream stream, String fileOut) {

		BufferedReader reader = null;
		try {

			// InputStream (is) must be set and initialized before
			reader = new BufferedReader(new InputStreamReader(stream));

			String line;
			while ((line = reader.readLine()) != null) {
				if (line.isEmpty()) {
					continue;
				}

				getSentenceFactory().parseSentence(line);
			}
		} catch (Exception ex) {
			// Do something
			System.out.println(ex.getMessage());
		} finally {
			try {
				if (reader != null) {
					reader.close();
				}
			} catch (Exception ex) {
				// Do something
			}

			// save the output to file
			try {
				FileUtils.writeFile(fileOut, result, true);
				System.out.println("Total Records: " + result.size());
			} catch (Exception ex) {
				System.out.println(ex.getMessage());
			}
		}
	}

	@Override
	public void onError(Exception ex, Object o, String message) {
		try {
			if (SentenceBase.logLevel >= 1) {
				System.out.println("error, " + ex.getMessage() + ", " + o + ", " + message);
			}
			result.add(ex.getMessage() + ", " + o + ", " + message);
		} catch (Exception exi) {
			System.out.println("message error notification exception; " + message);
		}
	}

	@Override
	public void onComplete(Object o) {
		try {
			if (SentenceBase.logLevel >= 2) {
				System.out.println("complete, " + o);
			}
			result.add(o.toString());
		} catch (Exception exi) {
			System.out.println("message complete notification exception; ");
		}
	}

	@Override
	public void onUpdate(Object o) {
		try {
			if (SentenceBase.logLevel >= 2) {
				System.out.println("update, " + o);
			}
			result.add(o.toString());
		} catch (Exception exi) {
			System.out.println("message update notification exception; ");
		}
	}

	public SentenceFactory getSentenceFactory() {
		return sentenceFactory;
	}
	
	private SentenceFactory sentenceFactory = new SentenceFactory();

	public static void main(String[] args) throws Exception {
		ConfigLoader config = null;
		try {
			config = new ConfigLoader("config/app.config", null);
		} catch (Exception ex) {
			throw new Exception("config resource not found: config/app.config");
		}

		AISParser aisparser = new AISParser();
		String path, fileIn, fileOut;

		if (args.length < 3) {
			throw new Exception("invalid arguments: java -jar AISParser.jar path file-in file-out [debug]");
		} else {
			path = args[0];
			fileIn = args[1];
			fileOut = args[2];
			
			if (args.length > 3) {
				if (args[3].toLowerCase().equals("all")) {
					SentenceBase.logLevel = 0;
				}
				if (args[3].toLowerCase().equals("debug")) {
					SentenceBase.logLevel = 1;
				}
				if (args[3].toLowerCase().equals("info")) {
					SentenceBase.logLevel = 2;
				}
				if (args[3].toLowerCase().equals("warn")) {
					SentenceBase.logLevel = 3;
				}
				if (args[3].toLowerCase().equals("error")) {
					SentenceBase.logLevel = 4;
				}
				if (args[3].toLowerCase().equals("fatal")) {
					SentenceBase.logLevel = 5;
				}
				if (args[3].toLowerCase().equals("off")) {
					SentenceBase.logLevel = 6;
				}
				if (args[3].toLowerCase().equals("trace")) {
					SentenceBase.logLevel = 7;
				}
			}
		}

		try {
			File initialFile = new File(path + "/" + fileIn);
			InputStream targetStream = new FileInputStream(initialFile);
			
			aisparser.parseMessageFile(config, targetStream, path + "/" + fileOut);
		} catch (Exception ex) {
			System.out.println(ex.getMessage());
		}
	}
}
`

## Using the parser with base station connection in a websocket server
- in testing

## Building live tracker for a base station
- in testing

## References
### AIS Libraries
* [GPSD](https://gpsd.gitlab.io/gpsd/)
* [AISMessages](https://github.com/tbsalling/aismessages)
* [DMA AisLib](https://github.com/dma-ais/AisLib)
* [LibAIS](https://github.com/schwehr/libais)
### Documents
* [e-Navigation Netherlands - Application Specific Messages](http://www.e-navigation.nl/asm)
* [NOAA/BOEM AIS Data Handler](https://coast.noaa.gov/data/marinecadastre/ais/AISDataHandlerTutorial_Jan2013.pdf)
* [GPS Data Format Introduction](https://www.academia.edu/37808562/GPS_Data_formats_An_Introduction_NMEA_format)
* [NMEA Reference Manual](https://www.sparkfun.com/datasheets/GPS/NMEA%20Reference%20Manual-Rev2.1-Dec07.pdf)
* [NMEA Revealed](https://gpsd.gitlab.io/gpsd/NMEA.html)
* [Encoding AIS Binary Messages in XML Format](http://ccom.unh.edu/sites/default/files/publications/Schwehr_07_IHR_Encoding_AIS_Binary_Messages_in_XML.pdf)
* [R-REC-M.1371-5/201402](https://www.itu.int/dms_pubrec/itu-r/rec/m/R-REC-M.1371-5-201402-I!!PDF-E.pdf)
