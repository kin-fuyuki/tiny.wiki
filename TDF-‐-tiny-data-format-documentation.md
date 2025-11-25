	#comment
	#: is custom format (you have to implement the parser for this yourself)
	:backtick `
	:brackets <
	{ class
	i id 1234
	{ object
	{ attributes
	itemwithoutvalue
	i number 1
	h hex FF
	b bin 1010
	B booltrue T
	B boolfalse F
	f float 3.14
	" text example
	' character x
	S textblock line 1
	line2
	\
	# linebreak+\+linebreak is the end of the string
	< customitem insert bracket data
	` customitem2 insert backtick data
	@ pointer class.id
	}
	}
	}
