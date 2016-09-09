Clone from: http://docs.brightcove.com/en/perform/brightcove-player/guides/webvtt-converter.html
Requirements:
The GitHub repository for pycaption
The GitHub repository for pycaption-cli
Edit from line 209 file pycaption/pycaption/webvtt.py:

`def write(self, caption_set, lang=''):
        """
        :type caption_set: CaptionSet
        """
        output = self.HEADER
        if caption_set.is_empty():
            return output

        caption_set = deepcopy(caption_set)

        # TODO: styles. These go into a separate CSS file, which doesn't really
        # fit the API here. Figure that out.  Though some style stuff can be
        # done in-line.  This format is a little bit crazy.

        # WebVTT's language support seems to be a bit crazy, so let's just
        # support a single one for now.
        if not lang:
            lang = list(caption_set.get_languages())[0]

        self.global_layout = caption_set.get_layout_info(lang)

        captions = caption_set.get_captions(lang)

        return output + '\n'.join(
            [self._write_caption(caption_set, caption) for caption in captions])`