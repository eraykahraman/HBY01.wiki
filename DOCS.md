# CANTOOLS LIB
pip install cantools

class DbcModel:
    def __init__(self, dbc_path):
        self.dbc_path = dbc_path
        self.db = None

    def load_dbc(self):
        """Load the DBC file."""
        try:
            self.db = cantools.database.load_file(self.dbc_path)  ## loads dbc file
        except Exception as e:
            print("Error loading DBC file:", e)
            self.db = None






# load dbc

 C:\Users\eray\pytders>
PS C:\Users\eray\pytders> & C:/Users/eray/pytders/myvenv/Scripts/python.exe c:/Users/eray/pytders/dbc.py
Help on Database in module cantools.database.can.database object:

class Database(builtins.object)
 |  Database(
 |      messages: Optional[list[cantools.database.can.message.Message]] = None,
 |      nodes: Optional[list[cantools.database.can.node.Node]] = None,
 |      buses: Optional[list[cantools.database.can.bus.Bus]] = None,
 |      version: Optional[str] = None,
 |      dbc_specifics: Optional[cantools.database.can.formats.dbc_specifics.DbcSpecifics] = None,
 |      autosar_specifics: Optional[cantools.database.can.formats.arxml.database_specifics.AutosarDatabaseSpecifics] = None,
 |      frame_id_mask: Optional[int] = None,
 |      strict: bool = True,
 |      sort_signals: Union[Callable[[list['Signal']], list['Signal']], Literal['default'], NoneType] = <function sort_signals_by_start_bit at 0x000002B8C101E660>
 |  ) -> None
 |
 |  This class contains all messages, signals and definitions of a CAN
 |  network.
 |
 |  The factory functions :func:`load()<cantools.database.load()>`,
 |  :func:`load_file()<cantools.database.load_file()>` and
 |  :func:`load_string()<cantools.database.load_string()>` returns
 |  instances of this class.
 |
 |  If `strict` is ``True`` an exception is raised if any signals are
 |  overlapping or if they don't fit in their message.
 |
 |  By default signals are sorted by their start bit when their Message object is created.
 |  If you don't want them to be sorted pass `sort_signals = None`.
 |  If you want the signals to be sorted in another way pass something like
 |  `sort_signals = lambda signals: list(sorted(signals, key=lambda sig: sig.name))`
 |
 |  Methods defined here:
 |
 |  __init__(
 |      self,
 |      messages: Optional[list[cantools.database.can.message.Message]] = None,
 |      nodes: Optional[list[cantools.database.can.node.Node]] = None,
 |      buses: Optional[list[cantools.database.can.bus.Bus]] = None,
 |      version: Optional[str] = None,
 |      dbc_specifics: Optional[cantools.database.can.formats.dbc_specifics.DbcSpecifics] = None,
 |      autosar_specifics: Optional[cantools.database.can.formats.arxml.database_specifics.AutosarDatabaseSpecifics] = None,
 |      frame_id_mask: Optional[int] = None,
 |      strict: bool = True,
 |      sort_signals: Union[Callable[[list['Signal']], list['Signal']], Literal['default'], NoneType] = <function sort_signals_by_start_bit at 0x000002B8C101E660>
 |  ) -> None
 |      Initialize self.  See help(type(self)) for accurate signature.
 |
 |  __repr__(self) -> str
 |      Return repr(self).
 |
 |  add_arxml(self, fp: <class 'TextIO'>) -> None
 |      Read and parse ARXML data from given file-like object and add the
 |      parsed data to the database.
 |
 |  add_arxml_file(
 |      self,
 |      filename: Union[str, ForwardRef('os.PathLike[str]')],
 |      encoding: str = 'utf-8'
 |  ) -> None
 |      Open, read and parse ARXML data from given file and add the parsed
 |      data to the database.
 |
 |      `encoding` specifies the file encoding.
 |
 |  add_arxml_string(self, string: str) -> None
 |      Parse given ARXML data string and add the parsed data to the
 |      database.
 |
 |  add_dbc(self, fp: <class 'TextIO'>) -> None
 |      Read and parse DBC data from given file-like object and add the
 |      parsed data to the database.
 |
 |      >>> db = cantools.database.Database()
 |      >>> with open ('foo.dbc', 'r') as fin:
 |      ...     db.add_dbc(fin)
 |
 |  add_dbc_file(
 |      self,
 |      filename: Union[str, ForwardRef('os.PathLike[str]')],
 |      encoding: str = 'cp1252'
 |  ) -> None
 |      Open, read and parse DBC data from given file and add the parsed
 |      data to the database.
 |
 |      `encoding` specifies the file encoding.
 |
 |      >>> db = cantools.database.Database()
 |      >>> db.add_dbc_file('foo.dbc')
 |
 |  add_dbc_string(self, string: str) -> None
 |      Parse given DBC data string and add the parsed data to the
 |      database.
 |
 |      >>> db = cantools.database.Database()
 |      >>> with open ('foo.dbc', 'r') as fin:
 |      ...     db.add_dbc_string(fin.read())
 |
 |  add_kcd(self, fp: <class 'TextIO'>) -> None
 |      Read and parse KCD data from given file-like object and add the
 |      parsed data to the database.
 |
 |  add_kcd_file(
 |      self,
 |      filename: Union[str, ForwardRef('os.PathLike[str]')],
 |      encoding: str = 'utf-8'
 |  ) -> None
 |      Open, read and parse KCD data from given file and add the parsed
 |      data to the database.
 |
 |      `encoding` specifies the file encoding.
 |
 |  add_kcd_string(self, string: str) -> None
 |      Parse given KCD data string and add the parsed data to the
 |      database.
 |
 |  add_sym(self, fp: <class 'TextIO'>) -> None
 |      Read and parse SYM data from given file-like object and add the
 |      parsed data to the database.
 |
 |  add_sym_file(
 |      self,
 |      filename: Union[str, ForwardRef('os.PathLike[str]')],
 |      encoding: str = 'utf-8'
 |  ) -> None
 |      Open, read and parse SYM data from given file and add the parsed
 |      data to the database.
 |
 |      `encoding` specifies the file encoding.
 |
 |  add_sym_string(self, string: str) -> None
 |      Parse given SYM data string and add the parsed data to the
 |      database.
 |
 |  as_dbc_string(
 |      self,
 |      *,
 |      sort_signals: Union[Callable[[list['Signal']], list['Signal']], Literal['default'], NoneType] = 'default',
 |      sort_attribute_signals: Union[Callable[[list['Signal']], list['Signal']], Literal['default'], NoneType] = 'default',
 |      sort_attributes: Union[Callable[[list[Union[tuple[Literal['dbc'], 'Attribute', None, None, None], tuple[Literal['node'], 'Attribute', 'Node', None, None], tuple[Literal['messa
ge'], 'Attribute', None, 'Message', None], tuple[Literal['signal'], 'Attribute', None, 'Message', 'Signal']]]], list[Union[tuple[Literal['dbc'], 'Attribute', None, None, None], tuple[Literal['node'], 'Attribute', 'Node', None, None], tuple[Literal['message'], 'Attribute', None, 'Message', None], tuple[Literal['signal'], 'Attribute', None, 'Message', 'Signal']]]], 
Literal['default'], NoneType] = None,
 |      sort_choices: Optional[Callable[[collections.OrderedDict[int, Union[str, ForwardRef('NamedSignalValue')]]], collections.OrderedDict[int, Union[str, ForwardRef('NamedSignalValue')]]]] = None,
 |      shorten_long_names: bool = True
 |  ) -> str
 |      Return the database as a string formatted as a DBC file.
 |      sort_signals defines how to sort signals in message definitions
 |      sort_attribute_signals defines how to sort signals in metadata -
 |         comments, value table definitions and attributes
 |
 |  as_kcd_string(
 |      self,
 |      *,
 |      sort_signals: Union[Callable[[list['Signal']], list['Signal']], Literal['default'], NoneType] = 'default'
 |  ) -> str
 |      Return the database as a string formatted as a KCD file.
 |
 |  as_sym_string(
 |      self,
 |      *,
 |      sort_signals: Union[Callable[[list['Signal']], list['Signal']], Literal['default'], NoneType] = 'default'
 |  ) -> str
 |      Return the database as a string formatted as a SYM file.
 |
 |  decode_message(
 |      self,
 |      frame_id_or_name: Union[int, str],
 |      data: bytes,
 |      decode_choices: bool = True,
 |      scaling: bool = True,
 |      decode_containers: bool = False,
 |      allow_truncated: bool = False
 |  ) -> Union[dict[str, Union[int, float, str, ForwardRef('NamedSignalValue')]], collections.abc.Sequence[Union[tuple['Message', collections.abc.Mapping[str, Union[int, float, str, ForwardRef('NamedSignalValue')]]], tuple['Message', bytes], tuple[int, bytes]]]]
 |      Decode given signal data `data` as a message of given frame id or
 |      name `frame_id_or_name`. Returns a dictionary of signal
 |      name-value entries.
 |
 |      If `decode_choices` is ``False`` scaled values are not
 |      converted to choice strings (if available).
 |
 |      If `scaling` is ``False`` no scaling of signals is performed.
 |
 |      >>> db.decode_message(158, b'\x01\x45\x23\x00\x11')
 |      {'Bar': 1, 'Fum': 5.0}
 |      >>> db.decode_message('Foo', b'\x01\x45\x23\x00\x11')
 |      {'Bar': 1, 'Fum': 5.0}
 |
 |      If `decode_containers` is ``True``, container frames are
 |      decoded. The reason why this needs to be explicitly enabled is
 |      that decoding container frames returns a list of ``(Message,
 |      SignalsDict)`` tuples which will cause code that does not
 |      expect this to misbehave. Trying to decode a container message
 |      with `decode_containers` set to ``False`` will raise a
 |      `DecodeError`.
 |
 |  encode_message(
 |      self,
 |      frame_id_or_name: Union[int, str],
 |      data: Union[collections.abc.Mapping[str, Union[int, float, str, ForwardRef('NamedSignalValue')]], collections.abc.Sequence[tuple[Union[ForwardRef('Message'), str, int], Union[bytes, collections.abc.Mapping[str, Union[int, float, str, ForwardRef('NamedSignalValue')]]]]]],
 |      scaling: bool = True,
 |      padding: bool = False,
 |      strict: bool = True
 |  ) -> bytes
 |      Encode given signal data `data` as a message of given frame id or
 |      name `frame_id_or_name`. For regular Messages, `data` is a
 |      dictionary of signal name-value entries, for container
 |      messages it is a list of (ContainedMessageOrMessageName,
 |      ContainedMessageSignals) tuples.
 |
 |      If `scaling` is ``False`` no scaling of signals is performed.
 |
 |      If `padding` is ``True`` unused bits are encoded as 1.
 |
 |      If `strict` is ``True`` all signal values must be within their
 |      allowed ranges, or an exception is raised.
 |
 |      >>> db.encode_message(158, {'Bar': 1, 'Fum': 5.0})
 |      b'\x01\x45\x23\x00\x11'
 |      >>> db.encode_message('Foo', {'Bar': 1, 'Fum': 5.0})
 |      b'\x01\x45\x23\x00\x11'
 |
 |  get_bus_by_name(self, name: str) -> cantools.database.can.bus.Bus
 |      Find the bus object for given name `name`.
 |
 |  get_message_by_frame_id(self, frame_id: int) -> cantools.database.can.message.Message
 |      Find the message object for given frame id `frame_id`.
 |
 |  get_message_by_name(self, name: str) -> cantools.database.can.message.Message
 |      Find the message object for given name `name`.
 |
 |  get_node_by_name(self, name: str) -> cantools.database.can.node.Node
 |      Find the node object for given name `name`.
 |
 |  is_similar(
 |      self,
 |      other: 'Database',
 |      *,
 |      tolerance: float = 1e-12,
 |      include_format_specifics: bool = True
 |  ) -> bool
 |      Compare two database objects inexactly
 |
 |      This means that small discrepanceies stemming from
 |      e.g. rounding errors are ignored.
 |
 |  refresh(self) -> None
 |      Refresh the internal database state.
 |
 |      This method must be called after modifying any message in the
 |      database to refresh the internal lookup tables used when
 |      encoding and decoding messages.
 |
 |  ----------------------------------------------------------------------
 |  Readonly properties defined here:
 |
 |  buses
 |      A list of CAN buses in the database.
 |
 |  dbc
 |      An object containing dbc specific properties like e.g. attributes.
 |
 |  version
 |      The database version, or ``None`` if unavailable.