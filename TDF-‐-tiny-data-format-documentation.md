	#comment
	#: is custom format (you have to implement the parser for this yourself)
	:backtick ``
	:brackets <>
	class
		id:1234
		object
			attributes
				itemwithoutvalue
	#all tabs after key/between key and value are ignored
				number			i	1
				hex				#	FF
				bin				b	1010
				booltrue				B	T
				boolfalse				B	F
				float			f	3.14
				text			"	example
				customitem		<	insert bracket data
				customitem2		`	insert backtick data
				textblock		"	example line 1
	line 2
	\
	# linebreak+\+linebreak is the end of the string