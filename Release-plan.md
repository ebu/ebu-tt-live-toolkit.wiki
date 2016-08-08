Below is the release plan for the EBU-TT Live interoperability toolkit. For details about the components and implementation details, please see the [[Components]] page.  

<table class="confluenceTable">
        <tbody>
            <tr>
                <th class="confluenceTh">#</th>
                <th class="confluenceTh">Source</th>
                <th colspan="1" class="confluenceTh"><span style="color: rgb(0,0,0);">Processor</span></th>
                <th class="confluenceTh">Consumer</th>
                <th colspan="1" class="confluenceTh">Validator</th>
                <th colspan="1" class="confluenceTh">Carriage</th>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">0</td>
                <td colspan="5" class="confluenceTd">
                    <p>Assemble and brief the developers.</p>
                    <p>Write guidelines for contributors: explain the basic architecture, MVP, clarify what it isn't.</p>
                    <p>Assign roles.</p>
                    <p>Create Github repository.</p>
                </td>
            </tr>
            <tr>
                <td class="confluenceTd"><a href="https://github.com/ebu/ebu-tt-live-toolkit/milestone/1">1</a></td>
                <td class="confluenceTd">
                    <p><span><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#fixed-input-producer">Fixed input producer</a></span></p>
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#reference-clock">Reference clock</a></p>
                </td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td class="confluenceTd"><span><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#simple-part-3-consumer">Simple Part 3 consumer (XML validation)</a></span></td>
                <td colspan="1" class="confluenceTd"><span><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#xsd">XSD</a></span></td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
            </tr>
            <tr>
                <td class="confluenceTd"><a href="https://github.com/ebu/ebu-tt-live-toolkit/milestone/2">2</a></td>
                <td class="confluenceTd">
                    <p><span><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#user-input-producer">User input producer</a></span></p>
                </td>
                <td colspan="1" class="confluenceTd">
                    <p>&nbsp;</p>
                </td>
                <td class="confluenceTd"><span><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#semantic-validator">Simple Part 3 consumer (Semantic validation)</a></span></td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd"><a href="https://github.com/ebu/ebu-tt-live-toolkit/milestone/3">3</a></td>
                <td colspan="1" class="confluenceTd">
                    <p><span><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#part-1-cued">Part 1 cued</a></span></p>
                </td>
                <td colspan="1" class="confluenceTd">
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#simple-noise-introducer">Simple noise introducer</a></p>
                </td>
                <td colspan="1" class="confluenceTd"><span><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#ebu-tt-d-encoder">EBU-TT-D encoder</a></span></td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd"><span><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#websocket-carrier">WebSocket carrier</a></span></td>
            </tr>
            <tr>
                <td class="confluenceTd"><a href="https://github.com/ebu/ebu-tt-live-toolkit/milestone/4">4</a></td>
                <td class="confluenceTd">
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#teletext-to-part-3">Teletext-to-Part 3</a></p>
                </td>
                <td colspan="1" class="confluenceTd">
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#complex-noise-introducer">Complex noise introducer</a></p>
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#handover-node">Handover node</a></p>
                </td>
                <td class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd"><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#downstream-validator">Downstream validator</a></td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd"><a href="https://github.com/ebu/ebu-tt-live-toolkit/milestone/5">5</a></td>
                <td colspan="1" class="confluenceTd">
                    <p>&nbsp;</p>
                </td>
                <td colspan="1" class="confluenceTd">
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#switcher-node">Switcher node</a></p>
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#distributor-node"><span>&nbsp;</span>Distributor node</a></p>
                    <p><span><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#delay-node">Delay node</a></span></p>
                </td>
                <td colspan="1" class="confluenceTd"><span><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#archiver">Archiver</a></span></td>
                <td colspan="1" class="confluenceTd">&nbsp;</td>
                <td colspan="1" class="confluenceTd">
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#sdi-carrier">SDI carrier</a></p>
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#rtp-carrier">RTP carrier</a></p>
                </td>
            </tr>
        </tbody>
    </table>
